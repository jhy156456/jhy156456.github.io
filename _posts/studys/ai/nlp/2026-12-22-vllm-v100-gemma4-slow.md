---
layout: blog
study: true
category: study
background: green
categories: [ ai/nlp ]
title: "[nlp] V100에서 vLLM으로 Gemma 4 26B 실행 시 느린 문제"
date: 2026-12-22 08:25:00 +0900
tags:
  - ai
  - nlp
  - llm
  - vllm
  - v100
  - gemma
---

# 환경

- GPU : V100 32GB 1장
- 모델 : Gemma 4 26B-A4B 4bit(QAT, W4A16)
- vLLM : V100에서 실행되도록 직접 빌드한 버전

# 문제

모델은 올라가는데 토큰 1개 만드는데 4.2초가 걸렸다.  
1만 7천 토큰짜리 입력은 16분이 지나도 끝나지 않았다.

# 원인

## 1. torch.compile

`--enforce-eager` 옵션으로 컴파일을 끄니까 토큰당 4,250ms -> 80ms로 줄었다.

프로파일을 떠보니 4bit 연산 커널이 GPU 시간의 99.5%를 쓰고 있었다.  
커널 안에 토큰 수에 따라 작은 타일, 큰 타일을 고르는 분기가 있는데 torch.compile이 이 분기를 큰 타일로 고정시켜 버려서, 토큰 1개를 만들 때도 큰 타일로 계산하고 있었다.

해당 커널을 vLLM custom op으로 등록해서 컴파일 대상에서 빼니까 토큰당 40ms가 됐다.

## 2. 긴 입력

생성은 빨라졌는데 1만 토큰이 넘는 입력은 여전히 느렸다.

V100에서는 vLLM의 4bit 연산이 Triton 커널로 실행되는데, Triton 3에는 V100(Volta)용 텐서코어 연산이 없다. 그래서 행렬곱을 일반 연산으로 하고 있었다.  
입력이 길 때는 4bit를 fp16으로 풀어서 cuBLAS로 계산하게 바꿨고 368초까지 줄였다. 그래도 쓸 수 있는 속도는 아니었다.

# 해결

## 1Cat-vLLM

직접 고치는건 여기까지 하고 찾아보니 V100용으로 커널을 따로 만들어둔 vLLM fork가 있었다.

```bash
vllm serve <모델 경로> \
  --attention-backend FLASH_ATTN_V100 \
  --kv-cache-dtype float16 \
  --max-model-len 32768 \
  --max-num-seqs 8
```

- `--attention-backend FLASH_ATTN_V100` : 안주면 Gemma 4는 Triton으로 실행된다.
- `--kv-cache-dtype float16` : 이게 중요했다. 기본값이 int8인데 V100용 attention 커널은 fp16에서만 동작한다. int8로 실행하면 다시 Triton으로 빠진다.

## 결과

| | 1만 7천 토큰 입력, 첫 토큰까지 | 생성 속도 |
|---|---|---|
| 처음 | 16분 이상 (안끝남) | 토큰당 4.2초 |
| 직접 수정 | 368초 | 25 tok/s |
| 1Cat-vLLM (KV int8) | 112초 | 34 tok/s |
| 1Cat-vLLM (KV fp16) | 7.95초 | 35 tok/s |

fp16은 int8보다 KV cache를 두배로 쓰기 때문에 동시에 처리할 수 있는 토큰 수는 절반정도로 줄어든다.

# 정리

- vLLM에서 속도가 이상하게 느리면 `--enforce-eager`를 켜고 비교해본다. 차이가 크면 컴파일쪽 문제다.
- 프로파일에서 어떤 커널이 실행되는지 이름을 확인한다. 옵션을 줬어도 다른 커널로 빠지는 경우가 있다.
- 오래된 GPU는 직접 고치기 전에 전용 fork가 있는지 먼저 찾아보자..

---
참고  
[1] https://github.com/1CatAI/1Cat-vLLM  
[2] https://docs.vllm.ai/en/latest/configuration/optimization.html
