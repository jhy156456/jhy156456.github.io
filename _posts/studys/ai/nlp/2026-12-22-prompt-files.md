---
layout: blog
study: true
category: study
background: green
categories: [ ai/nlp ]
title: "[nlp] DB에 있는 프롬프트 파일로 관리하기"
date: 2026-12-22 09:05:00 +0900
tags:
  - ai
  - nlp
  - llm
  - prompt
  - mongodb
---

# 기존 방식

프롬프트를 MongoDB에 저장해두고 서버가 읽어서 사용하고 있었다.  
배포하지 않고 프롬프트만 바꿀 수 있어서 편한데 개수가 늘어나니 불편한 점이 생겼다.

- 누가 언제 무엇을 바꿨는지 알 수 없다.
- 이전 내용으로 되돌리기 어렵다.
- 개발 DB와 운영 DB의 내용이 달라져도 모른다.
- 윈도우 터미널(cp949)에서 한글을 직접 넣으면 `???`로 깨져서 저장될 수 있다.

# 변경한 방식

서버가 DB에서 읽는 것은 그대로 두고 원본을 파일로 옮겼다.

- 파일 하나 = 프롬프트 하나
- 파일 이름 = 프롬프트 이름
- UTF-8로 저장하고 git으로 관리

```text
prompts/
  rag_answer.md
  query_rewrite.md
  table_title.md
```

## 수정 순서

1. md 파일 수정
2. 스크립트로 바뀐 내용 확인 (DB에는 안씀)
3. `--apply` 옵션으로 DB 반영
4. DB에서 다시 파일로 내보내서 git diff가 없는지 확인

## 반영 스크립트

```python
import argparse
import json
from datetime import datetime
from pathlib import Path

from pymongo import MongoClient

parser = argparse.ArgumentParser()
parser.add_argument("--dir", required=True)
parser.add_argument("--apply", action="store_true")
parser.add_argument("--only", nargs="*")
args = parser.parse_args()

col = MongoClient("mongodb://localhost:27017")["chat"]["prompt"]
current = {d["name"]: d["content"] for d in col.find()}

changed = {}
for path in sorted(Path(args.dir).glob("*.md")):
    if args.only and path.stem not in args.only:
        continue
    text = path.read_text(encoding="utf-8")
    if "\ufffd" in text:
        raise SystemExit(f"글자가 깨진 파일 : {path}")
    if current.get(path.stem) != text:
        changed[path.stem] = text
        print("변경 :", path.stem)

if args.apply and changed:
    backup = Path(f"backup_{datetime.now():%Y%m%d_%H%M%S}.json")
    backup.write_text(json.dumps(current, ensure_ascii=False, indent=2), encoding="utf-8")
    for name, content in changed.items():
        col.update_one({"name": name}, {"$set": {"content": content}}, upsert=True)
    print(f"{len(changed)}개 반영, 백업 : {backup}")
```

- 옵션 없이 실행하면 바뀐 프롬프트 이름만 출력한다. 실수로 운영 DB에 반영하는 것을 막기 위함이다.
- 반영하기 전에 현재 DB 내용을 파일로 백업한다.
- `\ufffd`는 글자가 깨졌을 때 들어가는 문자이다. 파일에 있으면 이미 깨진 것이므로 중단한다.

## 좋아진 점

- git diff로 바뀐 문장을 볼 수 있다.
- 되돌릴 때는 이전 커밋의 파일을 꺼내서 다시 반영하면 된다.
- 코드와 프롬프트를 같은 커밋에 넣을 수 있다.
- 사이트마다 프롬프트가 다르면 폴더를 나누고 `--dir`만 바꾸면 된다.

프롬프트를 바꾼 다음 테스트하는 방법은 [프롬프트 수정 후 원래 되던 질문이 안될 때](/2026/12/22/prompt-change-check.html)에 정리했다.
