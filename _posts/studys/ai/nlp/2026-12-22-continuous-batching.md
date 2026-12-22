---
layout: blog
study: true
category: study
background: green
categories: [ ai/nlp ]
title: "[nlp] static batching vs continuous batching (max-num-seqs)"
date: 2026-12-22 08:40:00 +0900
tags:
  - ai
  - nlp
  - llm
  - vllm
  - batching
---

# [nlp] static batching vs continuous batching

LLM 서버에 여러 명이 동시에 질문했을 때 처리하는 방식

## static batching

- 요청을 모아서 한 번에 처리하고, 전부 끝나면 다음 묶음을 처리한다.
- 답변 길이가 다 다르기 때문에 짧은 답변은 먼저 끝나도 긴 답변이 끝날 때까지 기다려야 한다.
- 그 동안 GPU 자리가 비어있다.

## continuous batching

- 토큰을 하나 만들 때마다 묶음을 다시 구성한다.
- 끝난 요청은 바로 빠지고 기다리던 요청이 그 자리에 들어간다.
- vLLM이 사용하는 방식

```text
static      A A A A A A
            B B - - - -     <- B가 끝났지만 자리는 비어있음
                        C C

continuous  A A A A A A
            B B C C D D     <- B가 끝나자마자 C가 들어옴
```

## max-num-seqs

- vLLM에서 동시에 처리할 최대 요청 수
- 이 숫자를 넘는 요청은 대기한다.
- 크게 하면 동시에 많이 처리하지만 KV cache를 나눠쓰게 된다. 메모리가 부족하면 처리하던 요청을 멈추고 나중에 다시 계산(preemption)한다.

### 4 -> 8로 변경해본 결과

V100 32GB에 Gemma 4 26B 4bit를 올리고 8명이 동시에 200토큰씩 요청했을 때

| | 4 | 8 |
|---|---|---|
| 8명 모두 끝날 때까지 | 13.4초 | 7.6초 |
| 첫 응답 (가장 늦은 사람) | 6.95초 | 0.44초 |

- 4일 때는 뒤에 4명이 앞에 4명이 끝날 때까지 기다린다. 화면에서는 7초동안 아무것도 안나온다.
- 8로 바꾸니 한 명당 생성 속도는 30.8 -> 27.8 tok/s로 조금 떨어졌다.
- 혼자 쓸 때 속도는 똑같다.
- 16명이 동시에 요청하면 다시 8명씩 대기한다. 더 올리지는 않았는데 긴 입력이 겹치면 KV cache가 부족해지기 때문이다.

## 값 정하는 방법

1. vLLM 실행 로그에서 `GPU KV cache size`(토큰 수)를 확인한다.
2. 보통 요청 하나가 쓰는 토큰 수(입력 + 출력)로 나눈다.
3. 그 근처 값에서 동시 요청 테스트를 해보고 정한다.

동시 요청 테스트는 아래처럼 간단하게 할 수 있다.

```python
import asyncio, time
from openai import AsyncOpenAI

client = AsyncOpenAI(base_url="http://localhost:8000/v1", api_key="none")

async def ask():
    start = time.time()
    first = None
    stream = await client.chat.completions.create(
        model="chat", max_tokens=200, stream=True,
        messages=[{"role": "user", "content": "도커에 대해 자세히 설명해줘"}])
    async for chunk in stream:
        if first is None and chunk.choices and chunk.choices[0].delta.content:
            first = time.time() - start
    return first, time.time() - start

async def main(n):
    for first, total in await asyncio.gather(*[ask() for _ in range(n)]):
        print(f"첫 응답 {first:.2f}초, 전체 {total:.2f}초")

asyncio.run(main(8))
```

---
참고  
[1] https://www.anyscale.com/blog/continuous-batching-llm-inference  
[2] https://docs.vllm.ai/en/latest/configuration/optimization.html
