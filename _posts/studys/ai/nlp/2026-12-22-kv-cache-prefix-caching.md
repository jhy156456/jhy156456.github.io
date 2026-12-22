---
layout: blog
study: true
category: study
background: green
categories: [ ai/nlp ]
title: "[nlp] KV cache, prefix caching"
date: 2026-12-22 08:30:00 +0900
tags:
  - ai
  - nlp
  - llm
  - vllm
  - kv cache
---

# [nlp] KV cache, prefix caching

## prefill, decode

LLM이 답변을 만드는 과정은 두 단계로 나뉜다.

- prefill : 입력 전체를 한 번에 계산하는 단계. 입력이 길수록 오래걸린다.
- decode : 토큰을 하나씩 만드는 단계. 답변이 길수록 오래걸린다.
- 첫 글자가 나올 때까지 걸리는 시간(TTFT)은 대부분 prefill 시간이다.

## KV cache

- 토큰을 하나 만들 때마다 앞에 있는 모든 토큰의 Key, Value가 필요하다.
- 매번 다시 계산하지 않고 한 번 계산한 Key, Value를 GPU 메모리에 저장해두는 것
- 토큰 수에 비례해서 메모리를 사용한다.
- 요청 하나 안에서 재사용하는 것이다.

## prefix caching

- KV cache를 다른 요청에서도 재사용하는 방법
- 입력의 앞부분(prefix)이 똑같으면 그 부분은 prefill을 건너뛴다.
- 답변 내용은 달라지지 않고 prefill 시간만 줄어든다.

### 동작 방식 (vLLM)

토큰을 일정한 크기의 블록으로 나누고 블록마다 hash를 만든다. 이때 앞 블록의 hash도 같이 넣는다.

```text
블록1 = hash(블록1 토큰)
블록2 = hash(블록1 hash, 블록2 토큰)
블록3 = hash(블록2 hash, 블록3 토큰)
```

- 블록2가 달라지면 블록3은 내용이 같아도 hash가 달라진다.
- 즉 중간에 한 글자가 바뀌면 그 뒤는 전부 다시 계산한다.
- 꽉 찬 블록만 저장한다.
- 메모리가 부족하면 오래 안쓴 블록부터 지운다. 그래서 사용자가 많으면 앞부분이 같아도 재사용이 안될 수 있다.

### 효과가 있는 경우

- 시스템 프롬프트가 길고 항상 똑같을 때
- 도구(tool) 목록이 길 때
- 같은 문서를 두고 여러번 질문할 때
- 대화가 길어질 때 (이전 대화가 앞부분이 됨)

### 효과가 없는 경우

- 시스템 프롬프트 앞쪽에 현재 시간, 사용자 이름, 요청 ID 등을 넣은 경우

```text
# 재사용 안됨
현재 시간은 2026-12-22 08:30:12 입니다. 당신은 ... (긴 설명)

# 재사용 됨
당신은 ... (긴 설명)
현재 시간은 2026-12-22 08:30:12 입니다.
```

바뀌는 값은 뒤로 보내는게 좋다. 단, 도구 목록이 시스템 프롬프트 뒤에 붙는 모델은 시스템 프롬프트 끝에 넣어도 도구 목록이 다시 계산된다.  
실제로 겪은 내용은 [이어서 질문할 때만 30초 걸리는 문제](/2026/12/22/vllm-followup-slow.html)에 정리했다.

### 확인 방법

vLLM 로그에서 `Prefix cache hit rate`를 볼 수 있다.  
요청별로 보려면 `--enable-prompt-tokens-details` 옵션으로 실행 후 응답에서 확인한다.

```python
res = client.chat.completions.create(model="chat", messages=messages)
print(res.usage.prompt_tokens)                          # 전체 입력 토큰
print(res.usage.prompt_tokens_details.cached_tokens)    # 재사용한 토큰
```

---
참고  
[1] https://docs.vllm.ai/en/latest/features/automatic_prefix_caching.html  
[2] https://docs.vllm.ai/en/latest/design/prefix_caching.html  
[3] https://arxiv.org/abs/2309.06180
