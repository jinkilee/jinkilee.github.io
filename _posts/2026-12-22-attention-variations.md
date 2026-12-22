---
layout: post
title: Attention Variations (MHA, MQA, GQA)
date: 2026-12-22 02:45:00+0900
description: MHA, MQA, GQA를 레이어별 Q, K, V shape으로 비교하며 KV Cache를 줄이는 방향 살펴보기
tags: llm inference
categories: llm
---

어탠션 Variation에 대해서 공부해봤다. 가장 기본적인 어탠션(MHA)부터 약간의 변형이 어떤 형식으로 이루어지는지 방향을 알아보고 마지막에 뭔가 의문을 던져보고 글을 마무리하려고 한다.

#### 가장 기본적인 어탠션

Multi-Head Attention(MHA)로 Attention is All You Need 라는 엄청 유명한 논문의 구현체이다. 뭐가 Q이고, K이고, V인지 알아보기보다는 우선 여기에서 주어진 모델 아키택쳐 별로 shape이 어떤 식으로 출력되는지 알아보자.

주어진 가정은 아래와 같다.

- inputs = 3 token [start, i, love]
- outputs = 2 token [you, end]
- num layers: 3
- num head : 8
- head dimension: 64

위와 같은 가정에 대해서 MHA를 보면 아래와 같다.

<div class="text-center">
  <img src="/assets/img/posts/attention-variations/mha.png" alt="Multi Head Attention 레이어 별 shape" class="img-fluid">
  <div class="caption">[그림1] Multi Head Attention 레이어 별 shape</div>
</div>

위 표에 대해서 잠깐 설명해보자. prefill 단계에서 Q를 보면 (1, 8, 3, 64)이다. (batch size, num_heads, num_input_tokens, head_dimension) 이렇게 된다. decode 단계에서 Q에서는 입력 토큰이 1개니까 Q가 (1, 8, 1, 64)이다. 그러면 Query가 의미하는 것이 무엇인지 알 수 있다. Query는 결국 지금 처리하고 있는 입력을 의미한다.

자 그러면 이제 어탠션 연산시 사용되는 K, V 사이즈를 볼까? prefill 단계에서 K, V는 똑같이 (1, 8, 3, 64) 이다. 그런데 decode 단계에서는 (1, 8, 4, 64), (1, 8, 5, 64) 이렇게 토큰 하나씩 생성될 때마다 num_input_tokens가 하나씩 늘어난다. 그러면 K, V가 의미하는 것이 무엇인지 알 수 있다. Query와 K, V는 (Q @ K_t) @ V 이런식으로 연산이 되는데, (단, @는 메트릭스 곱 연산) 그 의미를 생각해보면 Query에 대해서 이전 입력들에 대해서 모두 cosine similarity를 구하는 셈이다. 그러면 Key와 Value의 역할을 알 수 있다. Key와 Value는 결국 Query와 비교하는 대상들이고, 그 대상들은 이전의 모든 토큰들이 된다. 그 과정을 모두 계산하는 것이 비효율적이기 때문에 Cache로 미리 계산해둔 것이 KV Cache인 것이다.

#### Multi Query Attention(MQA)와 Group Query Attention(GQA)

MQA에서는 헤드 당 있는 K, V를 하나의 K, V를 공유하는 형태로 바꾼다. 논문에서는 그렇게 해도 성능이 별로 안 떨어진다고 나온다. GQA는 "야, K, V 하나 공유하는건 좀 별로야. 헤드 마다 K, V가 필요한건 아니지만, 몇 개(group)정도는 필요해. 헤드 2개당 하나씩"

<div class="text-center">
  <img src="/assets/img/posts/attention-variations/mqa.png" alt="Multi Query Attention 레이어 별 shape" class="img-fluid">
  <div class="caption">[그림2] Multi Query Attention 레이어 별 shape</div>
</div>

<div class="text-center">
  <img src="/assets/img/posts/attention-variations/gqa.png" alt="Group Query Attention 레이어 별 shape" class="img-fluid">
  <div class="caption">[그림3] Group Query Attention 레이어 별 shape</div>
</div>

KV Cache를 줄이기 위한 MQA, GQA의 방법은 꽤나 직관적인 방법이다. 그냥 KV Cache를 줄이자. 그런데 Multi Latent Attention에서는 압축하는 방법을 택한다.

어탠션 Variation을 보고 K, V를 어떻게 하면 줄일 수 있을까 하는 연구원들의 노고를 볼 수 있다. 이거를 압축하는 방법으로 MLA 라는 variation도 있다. (deepseek v2에서 사용)

#### 순간 생각났던 아이디어들

압축하는 방법이라고 하니 왠지 관심이 생긴다. jpeg 파일 역시 약간의 loss를 가정하고 HWC 형태로 decoding하니까... 꼭 모델에서 정확도 100%를 가정하지 말고, Loss가 있더라도, 그 Loss가 최대한 적으면 상관 없다는 방식으로 좀 생각해보면 KV Cache 등을 엄청 줄일 수 있겠다는 생각이 든다.
