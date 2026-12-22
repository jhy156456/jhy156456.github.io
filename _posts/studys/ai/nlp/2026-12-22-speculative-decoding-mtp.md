---
layout: blog
study: true
category: study
background: green
categories: [ ai/nlp ]
title: "[nlp] speculative decoding, MTP"
date: 2026-12-22 08:45:00 +0900
tags:
  - ai
  - nlp
  - llm
  - vllm
  - mtp
  - moe
---

# [nlp] speculative decoding, MTP

## speculative decoding

- LLM은 토큰을 한 번에 하나씩 만들기 때문에 느리다.
- 작은 모델이 다음 토큰 몇개를 미리 추측하고, 큰 모델이 한 번에 검사하는 방법

### 순서

1. 작은 모델(draft)이 토큰 2개를 추측한다.
2. 큰 모델이 2개를 한 번에 검사한다.
3. 맞은 토큰까지 사용하고, 틀린 자리는 큰 모델이 만든 토큰으로 바꾼다.
4. 반복

- 둘 다 맞으면 큰 모델을 1번 실행해서 토큰 3개를 얻는다. (추측 2개 + 큰 모델이 만든 다음 토큰 1개)
- 최종 결정은 큰 모델이 하기 때문에 답변 품질은 그대로이다.

## MTP (Multi-Token Prediction)

- 다음 토큰 하나가 아니라 여러개를 예측하도록 학습하는 방법
- 추측용 모델을 따로 구하지 않고 해당 모델에 맞춰 학습된 작은 모델이나 추가 레이어를 사용한다.
- Gemma 4는 assistant라는 이름으로 추측용 모델을 같이 제공한다.

## 빨라지는 조건

- 추측이 잘 맞아야 한다. (acceptance rate)
- 토큰 여러개를 검사하는 시간이 1개를 만드는 시간과 비슷해야 한다.

두번째 조건은 일반 모델에서는 대부분 맞다. 토큰을 1개 만들 때나 몇개 검사할 때나 가중치를 읽는 시간이 대부분이라 시간 차이가 크지 않다.

## MoE에서 해본 결과

| 모델 | MTP 없음 | MTP 사용 |
|---|---|---|
| Gemma 4 12B (RTX 5090 노트북) | 60 tok/s | 90 tok/s |
| Gemma 4 26B-A4B, MoE (V100) | 35.0 tok/s | 29.6 tok/s |

12B는 빨라졌는데 26B-A4B는 오히려 느려졌다.

### 이유

- 26B-A4B는 MoE(Mixture of Experts) 모델이다. 전문가 128개 중에서 토큰마다 8개를 골라서 사용한다.
- 토큰마다 고르는 전문가가 다르기 때문에 검사할 토큰이 늘어나면 읽어야하는 가중치도 같이 늘어난다.
- 토큰 1개 만드는 시간은 28ms인데 추측 2개를 검사하는 한 번은 71ms가 걸렸다.

계산해보면

- 추측이 맞은 비율은 55%, 한 번에 평균 2.1개의 토큰을 얻음
- 2.1개 / 71ms = 약 29.6 tok/s
- 1개 / 28ms = 약 35 tok/s

시간은 2.5배 걸리는데 토큰은 2.1배만 나오니까 손해다.  
GPU와 커널에 따라 다를 수 있으므로 켜기 전에 직접 비교해봐야 한다.

---
참고  
[1] https://arxiv.org/abs/2211.17192  
[2] https://docs.vllm.ai/en/latest/features/speculative_decoding/  
[3] https://huggingface.co/blog/moe
