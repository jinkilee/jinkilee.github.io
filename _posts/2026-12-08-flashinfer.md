---
layout: post
title: FlashInfer 읽어보기
date: 2026-12-08 23:02:00+0900
description: BSR 포맷, Tensor Core, CUDA Graph/JIT로 LLM 어텐션 커널을 최적화하는 FlashInfer 논문 정리
tags: llm inference paper-review
categories: paper-review
---

FlashInfer에 대해서 읽어봤다. 저번에 읽은 [PagedAttention]({% post_url 2026-11-30-pagedattention %})의 경우에는 메모리, 메모리, 메모리 이렇게 읽고 끝났다면, 이번 FlashInfer에서는 좀 더 종합적인 최적화가 들어가게 된다.

FlashInfer에서 LLM 추론의 속도를 높이기 위해 제안한 방법으로는 크게 3가지가 있다.

#### 1. BSR/BSM (Block-Sparse Row/Block-Sparse Matrix)

논문에서 BSR/BSM이 크게 구분없이 사용되는 것으로 보인다. 여기에서는 그냥 BSM으로 통일해서 이야기하려고 한다.

BSM의 핵심은 흩어져 있는 메모리 블록들이 (Paged Attention에서 다룬 그 블록) 어떻게 다뤄지는지에 대한 이야기이다. 우선 BSM에 대해서 이야기해보자. 사실 BSM에서 핵심으로 알아야 할 내용만 아래와 같이 정리해보면 간단하다.

```python
indptr = [0, 2, 4, 6]
indices = [1, 5, 2, 4, 1, 3]
```

이라고 했을 때, 블록의 모습을 아래와 같이 표현할 수 있다.

<div class="text-center">
  <img src="/assets/img/posts/flashinfer/bsr.png" alt="BSR 포맷" class="img-fluid">
  <div class="caption">[그림1] BSR 포맷 (출처: <a href="https://ydnyshhh.github.io/posts/flash_infer/">https://ydnyshhh.github.io/posts/flash_infer/</a>)</div>
</div>

indptr과 indices를 위 그림1과 같이 보자. indptr은 0부터 시작해서 0행까지 2개, 1행까지 4개, 2행까지 6개. 이런 뜻이다. indices는 열 번호이다. 그러면 indptr과 indices 이 두개가 있으면 우리는 아래와 같은 식을 통해 메모리의 non-zero block들을 접근할 수 있다.

```python
# 행 r의 블록들
indices[indptr[r]:indptr[r+1]]

# 행 r의 블록 개수
indptr[r+1] - indptr[r]
```

여기서 잠깐, 위 메모리는 어디에 있는 메모리인가? DRAM이다. GPU에서 DRAM이라고 하면 우리가 보통 "L40S GPU 메모리는 몇 기가에요" 라고 물을 때 그 메모리이다. 보통 이것이 DDR이나, 저전력 용에서는 LPDDR 같은 것을 사용한다. 이렇게 불연속적으로 이루어진 공간들이 indptr과 indices 정보를 통해 non-zero block 들만 골라서 SRAM에 연속적인 공간으로 둘 수 있다. 아래 그림2가 바로 그 과정이다. SRAM은 아래에서 조금 더 자세하게 설명할 것이지만, 쉽게 말해서 GPU 옆에 달라붙어있는 빠른 메모리라고 보면 된다.

<div class="text-center">
  <img src="/assets/img/posts/flashinfer/kv_gather.png" alt="Tensor Core 연산을 위한 HBM → SRAM 데이터 이동" class="img-fluid">
  <div class="caption">[그림2] Tensor Core 연산을 위한 HBM → SRAM 데이터 이동</div>
</div>

여기에서 한가지 집고 넘어갈 내용은 BSM은 16 단위라는 것. 왜 16일까? 다음에 이어서 이야기를 진행해보자.

#### 2. Compute Abstraction

논문에서 이 부분에서 나온 이야기의 핵심은 BSM으로 연속적으로 메모리 공간을 만든 이후 Tensor Core로 빠르게 돌린다 정도로 말하면 될 거 같다. 위 그림2는 조각 조각 흩어져 있는 페이지 블록들이 SRAM에 연속적인 공간으로 모이는 과정이다. 이 연속적인 공간을 사용해서 Tensor Core를 실행한다. SRAM의 속도가 HBM 속도보다 훨씬 빠르기 때문에 메모리로부터 데이터를 읽어들이는 시간을 크게 줄일 수 있다.

여기에서 우린 그냥 Tensor Core에 대해서 이야기해보자. Tensor Core는 쉽게 말해 (16, 16) x (16, 16) 행렬 곱셈 연산을 single instruction으로 one cycle에 실행하는 하드웨어 유닛이다. 여기에서 (16, 16) x (16, 16)이라고 말했지만, 이는 GPU 아키텍쳐마다 다르다. 예를 들어 Ampere에서 8이 중간에 섞여있었던 것 같기도 하고 그렇다.

논문에서 계속 나오는 말 중에 하나가, GPU 아키텍쳐가 여러 세대를 거쳐서 구조가 바뀌기 때문에 새로운 아키텍쳐의 GPU가 나오면 그에 맞게 커스텀하게 커널을 수정해야 최적화할 수 있다는 내용이 나온다. Nvidia GPU들의 기본 Tensor Core의 단위로 16은 거의 무조건 들어가기 때문에 BSM 크기를 16 단위로 맞춘것이다.

그러면 16단위로 나누어 떨어지지 않으면 무조건 Tensor Core는 못 쓰나? 그건 아니다. 예를 들어 12 크기의 행렬이여도 4칸 더 쓰레기 값으로 채워서 꾸역 꾸역 Tensor Core로 실행시키고 출력에서 4칸은 빼고, 이런식으로도 실행된다고 한다. 이건 사실 BSM의 내용과 이어진다. Tensor Core를 최적으로 사용할 수 있으려면 16단위로 KV Cache를 꽉꽉 채워서 연산할 수 있어야 하는데, 그러려면 KV Cache 블록이 16 단위로 나누어 떨어져야 한다.

#### 3. CUDA Graph & JIT 컴파일러

이 부분은 GPU 연산을 실행할 때 어떻게 스케줄링하는지에 대한 이야기이다. 스케줄링이라고 해서 OS에서 말하는 프로세스 스케줄링이랑은 좀 다르다. 여기에서 말하는 스케줄링은 조각 조각 나눠진 어텐션 연산들을 어느 GPU 스레드 블록에(CTA) 줄 것인지에 대한 스케줄링이다.

논문에서 나온 코드를 좀 보자.

```python
# 준비 단계
attn = AttentionWrapper(attn_spec, task_info, workspace)  # 여기에서 JIT 컴파일
g = torch.cuda.CUDAGraph()
attn.plan(seqlen_info)
with torch.cuda.graph(g):
    for layer in layers:
        attn.run(...)  # 여기에서 커널 실행시키면서 녹화 진행

# 생성 루프
while not finished:
    seqlen_info.update()    # 시퀀스 길이를 업데이트
    attn.plan(seqlen_info)  # CPU: 이번 step 스케줄 계산 -> workspace buffer에 복사
    g.replay()              # GPU: 녹화본 재생
```

준비단계에서 AttentionWrapper 선언한 시점에 커널은 정해진다. 이거를 .run을 통해서 cuda graph에 녹화한다. 그리고 생성된 루프에서 g.replay()를 통해서 launch가 실행되는 개념이다.

#### 4. Programming API

FlashInfer에서는 API를 제공한다. 즉, 1, 2, 3번에서 말한 최적화 기법을 직접 사용할 수 있도록 하는 API를 제공한다는 것이다. 이로 인하여 최신의 SGLang이나 vLLM에서는 FlashInfer를 기반으로 커널들이 구현되어 있다고 한다.
