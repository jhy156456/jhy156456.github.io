---
layout: blog
study: true
category: study
background: green
categories: [ ai/nlp ]
title: "[nlp] embedding vs rerank (bi-encoder, cross-encoder)"
date: 2026-12-22 08:18:00 +0900
tags:
  - ai
  - nlp
  - rag
  - embedding
  - rerank
---

# [nlp] embedding vs rerank

RAG에서 문서를 찾을 때 임베딩 검색만 쓰지 않고 rerank를 한 번 더 하는 이유 정리

## embedding (bi-encoder)

- 질문과 문서를 각각 따로 벡터로 만든 후 거리(유사도)를 비교하는 방법
- 문서 벡터는 미리 만들어서 벡터 DB에 저장해둘 수 있다.

### 장점

- 질문이 들어오면 질문 하나만 벡터로 바꾸면 되기 때문에 빠르다.
- 문서가 많아도 사용할 수 있다.

### 단점

- 문서 전체 내용이 벡터 하나로 압축된다.
- 질문과 문서를 같이 보지 않기 때문에 단어가 비슷하면 내용이 달라도 점수가 높게 나올 수 있다.

## rerank (cross-encoder)

- 질문과 문서를 하나로 붙여서 모델에 넣고 관련있는 정도를 점수로 받는 방법

```text
입력 : [질문] [구분자] [문서]
출력 : 0.9175
```

### 장점

- 질문과 문서를 같이 보기 때문에 정확하다.
- 점수가 0~1로 나오게 하면(sigmoid) 기준 점수를 정해서 관련없는 문서를 뺄 수 있다.

### 단점

- 질문이 들어올 때마다 모든 문서를 모델에 넣어야 한다. 미리 계산해 둘 수 없다.
- 문서가 10만개면 10만번 계산해야 하기 때문에 전체 검색에는 사용할 수 없다.

## 그래서 둘 다 사용한다

1. embedding으로 전체 문서에서 후보를 몇십개 뽑는다. (빠르게)
2. rerank로 후보들의 순서를 다시 매긴다. (정확하게)
3. 기준 점수보다 낮은 문서는 버린다.
4. 남은 문서 몇개만 LLM에 넣는다.

| | embedding | rerank |
|---|---|---|
| 입력 | 질문, 문서 따로 | 질문 + 문서 같이 |
| 출력 | 벡터 | 점수 |
| 미리 계산 | 가능 | 불가능 |
| 대상 | 문서 전체 | 후보 몇십개 |
| 모델 예시 | bge-m3 | bge-reranker-v2-m3 |

## 기준 점수

- 가장 점수가 높은 문서도 기준보다 낮으면 답변하지 않고 "관련 문서를 찾지 못했다"고 하는게 낫다. 관련없는 문서를 넣으면 LLM이 그걸로 답을 만들어 버린다.
- 기준 점수는 모델마다 다르다. 모델이나 최대 토큰 길이를 바꾸면 점수를 다시 확인해야 한다.
- 나는 bge-reranker-v2-m3에서 0.15를 사용하고 있다.

---
참고  
[1] https://www.sbert.net/examples/cross_encoder/applications/README.html  
[2] https://huggingface.co/BAAI/bge-reranker-v2-m3
