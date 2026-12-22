---
layout: blog
study: true
category: study
background: green
categories: [ ai/nlp ]
title: "[nlp] 프롬프트 수정 후 원래 되던 질문이 안될 때"
date: 2026-12-22 09:10:00 +0900
tags:
  - ai
  - nlp
  - llm
  - prompt
---

# 문제

사용자 질문에서 조건을 뽑아내는 프롬프트에 "언어" 항목 설명을 두 줄 추가했다.  
언어는 잘 뽑는데 원래 잘 되던 다른 질문이 안되기 시작했다. 같은 질문을 8번씩 돌려보니 아래와 같았다.

| | 언어 질문 | 원래 되던 질문 |
|---|---|---|
| 수정 전 | - | 8/8 |
| 수정 후 | 통과 | 0/8 |

추가한 항목만 테스트하고 기존 질문은 테스트를 안해서 늦게 알았다.

# 원인

프롬프트는 한 줄만 추가해도 다른 판단에 영향을 준다. 비슷한 경우가 몇 번 더 있었다.

- "제외할 조건" 항목 설명에 예시를 추가했더니 "6월에" 같은 일반 조건까지 제외할 조건에 넣음 -> 예시를 지우니 돌아옴
- 새 도구 설명에 업무 이름을 길게 나열했더니 다른 질문이 새 도구로 감 -> 설명을 짧게 줄이니 8/8로 돌아옴

# 해결

## 1. 기존 질문도 같이 테스트

수정한 프롬프트가 원래 처리하던 질문 목록을 만들어 두고, 수정 전/후 프롬프트로 같이 돌린다.

## 2. 여러번 돌리기

`temperature=0` 이어도 결과가 항상 같지는 않다.  
API로 부르는 모델에서 8/8 이던 질문이 25분 뒤에 같은 입력으로 1/8이 나온 적도 있다. 그래서 1번 맞았다고 끝내지 않고 8번씩 돌린다.

```python
def pass_count(prompt: str, question: str, expected: dict, n: int = 8) -> int:
    return sum(extract(prompt, question) == expected for _ in range(n))


for case in cases:
    before = pass_count(old_prompt, case["question"], case["expected"])
    after = pass_count(new_prompt, case["question"], case["expected"])
    mark = "  <- 확인" if after < before else ""
    print(f'{case["question"]} : {before}/8 -> {after}/8{mark}')
```

`extract`는 LLM을 호출해서 결과를 dict로 돌려주는 함수이다.

## 3. 한 번에 하나만 수정

프롬프트와 도구 설명을 같이 바꾸면 어떤 것 때문에 결과가 달라졌는지 알 수 없다. 하나씩 바꾸고 테스트한다.

## 4. 문장을 더 추가하지 않기

안되는 질문이 생길 때마다 예외 문장을 추가하면 다른 질문이 또 안된다.  
추가한 문장을 지워보고 원래대로 돌아오는지 먼저 확인한다.
