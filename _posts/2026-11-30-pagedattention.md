---
layout: post
title: PagedAttention 읽어보기
date: 2026-11-30 04:51:00+0900
description: OS의 Virtual memory 개념을 KV Cache 관리에 적용한 LLM 서빙 논문 PagedAttention(vLLM) 정리
tags: llm inference paper-review
categories: paper-review
---

PagedAttention. 한 동안 LLM 쪽으로는 잘 안 보고 있었어도 종종 들리던 논문이었다. 그만큼 영향력 있고 유명한 논문이라는 뜻이다. 읽어보니 정말로 영향력이 있을만 하다는 생각이 들었다. (또 신기했던건, 이 논문을 쓴 1저자가 한국인이었다는...)

#### 문제 의식

LLM 서빙을 할 때 프리필/디코딩 과정을 효율적으로 계산하기 위해 KV Cache를 사용하고 있고, LLM 서빙 시 높은 처리량(high throughput)을 달성하기 위해서는 KV Cache를 위한 공간 역시 많이 필요하다. 예를 들어서 OPT 175B는 96개의 레이어와 히든 사이즈 12,288로 구성되어 있다. 이 모델의 KV Cache 사이즈 최대 사이즈는 아래와 같다. (BF16 기준)

> (Key와 Value) x 레이어 수 x 히든 사이즈 x 비트 수 x 최대 토큰 길이<br>
> = 2 x 96 x 12288 x 2 x 2048<br>
> = 9GB

믿기 힘들 수 있겠지만, KV Cache 사이즈 만 9GB이다. 이 9GB는 GPU 메모리에 로딩되어 사용되는 9GB이다. 앞서 읽었던 [DistServe]({% post_url 2026-11-22-distserve %})에서도 KV Cache 메모리를 어떻게 해야 최대한 같은 노드 안에서 사용할지에 대해서 이야기했었고, 혹은 서로 다른 노드에서 사용한다면 InfiniBand 와 같은 높은 속도의 대역폭을 가지는 환경에서 사용하라고 했다. 위에서 KV Cache 메모리 사용량을 위해 사용한 계산식을 다시 봐보자.

> (Key와 Value) x 레이어 수 x 히든 사이즈 x 비트 수 x 최대 토큰 길이

최적화 분야에 관심이 있는 사람이라면 위 식에서 느끼는 점이 있을 것이다. 앞의 KV, 레이어, 히든 사이즈 이것들은 줄일 수 없는 것이다. 그런데 최대 입력 토큰 길이라고 한다면...

> 우리가 항상 최대 입력 토큰의 길이만큼 추론을 하는 것은 아니잖아?

#### 현 상황

논문이 발표되기 이전의 상태에서는 이 KV Cache가 거의 "관리"라는 것이 되지 않은 것으로 보인다.

<div class="text-center">
  <img src="/assets/img/posts/pagedattention/fig1.png" alt="기존 시스템에서의 KV Cache 관리" class="img-fluid">
  <div class="caption">[그림1] 기존 시스템에서의 KV Cache 관리</div>
</div>

그림1을 보면 이거 비효율적이라는 것이 눈에 훤히 보인다. 실제 입력 토큰은 7개 밖에 사용하지 않는데도 불구하고 최대 토큰 길이인 2048만큼을 사용하고 있다. "For score and seven years ago our" 이 입력을 보면, 7 토큰으로 구성되어 있는데, 시스템 입장에서는 입력이 실제로 들어오기 전에는 7 토큰이 들어올지 몇 토큰이 입력으로 들어올 지 알 수 없다. 따라서 2048개 만큼 할당해두고 보는 것이다. 그리고 출력을 생성할 때도 마찬가지이다. fathers brought forth &lt;eos&gt; 이렇게 되어 있는데, &lt;eos&gt;가 나올 때까지 계속 토큰을 생성해야 하는데 &lt;eos&gt;가 언제 나올지는 모르는것이다. 이 때 두 번째 토큰이 You only live 이렇게 들어오면, 그 토큰 역시 마찬가지이다. 거기에다가 첫번째 토큰과 두번째 토큰 사이에 공간인 External fragmentation 공간이 있다. 요청 간의 KV Cache 사이의 공간들. 이 공간들이 또 있다.

#### 아이디어

Virtual memory를 공부해봤던 사람이라면, 이 상황에 대해서 아이디어를 어렵지 않게 떠올릴 수 있다. Virtual memory를 잠시 설명하자면, "모든 프로그램은 4GB의 메모리 공간을 부여받는다". 라는 말도 안되는 개념이 사용된다. "내 컴퓨터 메모리가 8GB 밖에 안되는데?" 그럼에도 불구하고 4GB 메모리 공간을 부여받을 수 있는 것이 Virtual memory이다. 하나의 프로그램은 4GB를 부여받지만 실제로 이 공간을 프로그램이 다 사용하지 않는다. 따라서 메모리 공간을 블록 단위로 나눠서 실제로 사용되고 있는 공간만 물리 메모리에 연속되지 않은 공간으로 여기 저기 저장된다. 그러다가 어떤 프로그램이 더 많은 메모리를 사용하게 되면 물리 공간에 있는 메모리의 블록이 다시 할당되고, 오랫동안 사용되지 않는 메모리 블록은 스왑 영역으로 옮겨가고. 이런 식으로 동작한다.

Virtual memory는 현 OS에서 사용하고 있는 개념인데, 이 개념을 LLM 서빙에 적용한 것이 이 논문의 핵심이다.

#### PagedAttention

OS의 Virtual memory에서 그랬듯이, GPU의 KV Cache 영역의 메모리를 블록 단위로 나눈다. 나뉘어진 블록들은 실제 물리 GPU 메모리에 여기 저기 흩어진다. PagedAttention에서의 블록은 개수 단위이다. 실험에서 사용한 1, 2, 4, 8, 16, 32, ... 등이 있는데, KV 쌍이 1, 2, 4, 8, ... 개 단위로 블록으로 묶이는 것이다. 위에서 한 토큰에 대한 KV Cache는 OPT 175B 기준으로 4.50MB이다.

> (Key와 Value) x 레이어 수 x 히든 사이즈 x 비트 수<br>
> = 2 x 96 x 12288 x 2<br>
> = 4.50 MB

만일 16개 블록을 기준으로 사용했다면, 아래의 그림과 같이 GPU 메모리가 사용된다.

<div class="text-center">
  <img src="/assets/img/posts/pagedattention/fig2.png" alt="그림1을 PagedAttention 기준으로 구현하여 비교" class="img-fluid">
  <div class="caption">[그림2] 그림1을 PagedAttention 기준으로 구현하여 비교</div>
</div>

기존 방식과 비교하면 엄청난 메모리 크기의 차이가 난다. 기존 방식대로라면 무려 10GB이다. (기존 방식에서 2048+2048이 아니라 2048+512인 이유는 요청B가 최대 입력 요청이 512라서...) PagedAttention에서는 고작 144MB이다. 이거 기존 시스템과 비교를 하면 어마어마한 차이가 날 것 같은데 실제로 논문에서 아래와 같은 그림이 있다.

<div class="text-center">
  <img src="/assets/img/posts/pagedattention/fig3.png" alt="PagedAttention 구현체 vLLM과 기존 시스템 Orca의 KV Cache 사용량 비교" class="img-fluid">
  <div class="caption">[그림3] PagedAttention 구현체 vLLM과 기존 시스템 Orca의 KV Cache 사용량 비교</div>
</div>

그림3에서 보면 vLLM이라고 되어 있는데, PagedAttention을 구현한 구현체가 우리가 지금 많이 사용하고 있는 vLLM이다. 이 vLLM의 KV Cache 사용량을 보면 타 시스템 대비 압도적으로 효율적이다. vLLM에서는 노란, 빨간, 회색 영역이 거의 없다. 여기까지가 PagedAttention의 핵심이다.

여기에서 PagedAttention에서의 오버헤드에 대해서 잠깐 얘기해보자. 메모리 맵핑하는 것은 당연히 비용이 든다. 이거를 고려하면 추론 속도가 느려지는 것 아니야? Attention 연산만 놓고 보면 FasterTransformer보다 지연이 20~26% 높다고 한다. 그럴만 하다. 그런데 KV Cache는 Attention 연산에만 적용되지, 그 외 Linear 연산 등등에는 적용되지 않기 때문에 전체적으로 end-to-end로는 처리량이 훨씬 높다고 한다.

#### 적용

PagedAttention을 구현한 것이 vLLM이다. 그 외에 많은 프레임워크에서 사용하고 있는 beam search와 같은 알고리즘 등등의 디코딩 알고리즘도 소개되고 있다. 여기에도 PagedAttention을 적용해뒀다고 한다.

#### 실험 결과

마지막으로 실험 결과이다.

<div class="text-center">
  <img src="/assets/img/posts/pagedattention/fig4.png" alt="PagedAttention 실험 결과" class="img-fluid">
  <div class="caption">[그림4] PagedAttention 실험 결과</div>
</div>

실험을 보면 Normalized latency를 0~1로 뒀다. 1을 기준으로 가로 선을 쭉 그었을 때, 회색/빨강/노랑/초록/파란색의 x축 값이 req/s이다. 즉 초당 요청 몇 개를 처리할 수 있냐는 값이다. 여러 GPU 환경에서 2~3배정도 vLLM의 결과가 더 좋다.
