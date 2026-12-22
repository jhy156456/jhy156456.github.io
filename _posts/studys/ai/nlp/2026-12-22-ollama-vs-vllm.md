---
layout: blog
study: true
category: study
background: green
categories: [ ai/nlp ]
title: "[nlp] ollama vs vLLM"
date: 2026-12-22 08:22:00 +0900
tags:
  - ai
  - nlp
  - llm
  - ollama
  - vllm
---

# [nlp] ollama vs vLLM

둘 다 LLM을 내 서버에서 실행시켜 주는 프로그램. ollama를 쓰다가 vLLM으로 변경하면서 정리

## ollama

- 설치하고 `ollama run 모델명` 하면 바로 실행된다.
- GGUF 형식의 모델을 사용
- GPU 메모리가 부족하면 일부를 CPU로 돌려서라도 실행시켜 준다.
- 모델을 여러개 받아두고 요청할 때마다 바꿔서 쓸 수 있다. 안쓰는 모델은 메모리에서 내려간다.
- 개인 PC에서 혼자 쓰거나 테스트할 때 편하다.

## vLLM

- 여러 명이 동시에 쓰는 서버용으로 만들어진 추론 엔진
- 허깅페이스의 모델을 그대로 사용
- 실행할 때 GPU 메모리를 미리 잡아놓는다. (`--gpu-memory-utilization`)
- 서버 하나에 모델 하나를 올린다. 챗, 임베딩, rerank를 쓰려면 서버를 3개 실행해야 한다.
- 동시 요청 처리가 빠르다. ([continuous batching](/2026/12/22/continuous-batching.html))
- 앞부분이 같은 요청은 계산한 결과를 재사용한다. ([prefix caching](/2026/12/22/kv-cache-prefix-caching.html))
- 옵션이 많고 GPU, CUDA, 드라이버 버전을 맞춰야해서 설치가 번거롭다.

## 비교

| | ollama | vLLM |
|---|---|---|
| 설치 | 쉬움 | 버전 맞춰야 함 |
| 모델 형식 | GGUF | safetensors |
| 모델 변경 | 요청할 때 바로 | 서버 재시작 |
| 동시 사용자 | 적을 때 | 많을 때 |
| GPU 메모리 부족 | CPU로 나눠서 실행 | 실행 안됨 |
| 용도 | 개인, 테스트 | 서비스 |

## API

둘 다 OpenAI 형식의 API를 제공하기 때문에 코드는 주소와 모델명만 바꾸면 된다.

```python
from openai import OpenAI

# ollama
client = OpenAI(base_url="http://localhost:11434/v1", api_key="none")

# vLLM
client = OpenAI(base_url="http://localhost:8000/v1", api_key="none")
```

처음부터 주소와 모델명을 env로 빼두면 PC에서는 ollama, 서버에서는 vLLM을 사용할 수 있다.

## 언제 vLLM을 쓰는게 좋은가

- 여러 명이 동시에 사용할 때
- 시스템 프롬프트나 도구 목록이 길어서 요청마다 같은 내용이 반복될 때
- 챗, 임베딩, rerank를 같은 방식으로 실행하고 싶을 때

---
참고  
[1] https://docs.vllm.ai/en/latest/  
[2] https://github.com/ollama/ollama  
[3] https://arxiv.org/abs/2309.06180
