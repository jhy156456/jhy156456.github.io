---
layout: blog
study: true
category: study
background: green
categories: [ ai/nlp ]
title: "[nlp] LLM 양자화 정리 (W4A16, AWQ, QAT)"
date: 2026-12-22 08:23:00 +0900
tags:
  - ai
  - nlp
  - llm
  - quantization
  - vllm
---

# [nlp] LLM 양자화(quantization)

- 모델의 가중치를 더 적은 비트로 저장하는 방법
- 16bit -> 4bit로 바꾸면 가중치 용량이 약 1/4로 줄어든다.
- 큰 모델을 작은 GPU에 올리기 위해 사용한다.

## 용량 계산

`파라미터 수 x 비트 수 / 8`

- 26B 모델 16bit : 260억 x 2byte = 52GB
- 26B 모델 4bit : 260억 x 0.5byte = 13GB

실제로는 임베딩, norm 등은 16bit로 두고 스케일 값도 저장하기 때문에 더 크다. 사용중인 Gemma 4 26B-A4B 4bit는 16.4GB이다.  
여기에 KV cache 자리도 따로 필요하다.

## W4A16

- W : weight(가중치), A : activation(계산 중간값)
- 가중치는 4bit로 저장하고 계산은 16bit로 한다는 뜻
- 계산할 때 4bit를 다시 16bit로 풀어서 사용한다.

## 언제 양자화하는가

### PTQ (Post-Training Quantization)

- 학습이 끝난 모델을 양자화하는 방법
- 다시 학습하지 않아도 돼서 간단하다.
- AWQ : 샘플 데이터를 넣어보고 중요한 가중치의 오차를 줄이는 방식
- GPTQ : 양자화하면서 생긴 오차를 나머지 가중치로 보정하는 방식

### QAT (Quantization-Aware Training)

- 학습할 때부터 양자화될 것을 고려해서 학습하는 방법
- 같은 4bit면 보통 PTQ보다 성능이 덜 떨어진다.
- 모델을 만든 곳에서 제공해줘야 쓸 수 있다. Gemma가 QAT 버전을 제공한다.

## 4bit면 무조건 빠른가?

아니다. RTX 5090 노트북에서 Gemma 4 E4B를 vLLM으로 비교한 결과

| | 4bit AWQ | 원본(16bit) |
|---|---|---|
| 가중치 | 9.7GiB | 15.2GiB |
| 생성 속도 | 21.7 tok/s | 74 tok/s |

- 용량은 줄었는데 속도는 3배 이상 느렸다. 메모리에 원본이 들어가서 원본으로 사용했다.
- 같은 노트북에서 26B-A4B QAT 4bit는 143 tok/s가 나왔다. 4bit라서 느린건 아니다.
- 같은 4bit라도 저장 형식과 GPU에 따라 사용하는 커널이 다르기 때문에 직접 재봐야 한다.

V100에서는 4bit용 커널이 GPU에 맞지 않아서 토큰 하나에 4.2초가 걸린 적도 있다. ([V100에서 느린 문제](/2026/12/22/vllm-v100-gemma4-slow.html))

## 정리

- 원본이 GPU에 들어가면 원본부터 사용해본다.
- 안들어가면 QAT 버전이 있는지 먼저 찾아본다.
- 바꾼 다음엔 속도 뿐 아니라 답변도 비교해야 한다. 위 AWQ 버전은 JSON만 답하라고 해도 설명을 길게 써서 중간에 잘렸다.

---
참고  
[1] https://huggingface.co/docs/transformers/main/en/quantization/concept_guide
