---
layout: blog
study: true
background: purple
category: study
categories: python/backend
title: "[python] 윈도우에서 저장한 파일 경로를 리눅스에서 못 찾는 문제"
date: 2026-12-22 08:15:00 +0900
tags:
  - python
  - pathlib
  - windows
  - linux
---

# 문제

웹에서 pdf를 열면 `Failed to load PDF` 오류가 발생했다. API 응답은 404였다.  
서버에 들어가서 확인해보니 파일은 있었다.

# 원인

DB에 저장된 파일 경로가 아래와 같았다.

```text
static\data\pdf\manual.pdf
```

윈도우에서 실행한 서버로 업로드한 파일이라 경로가 역슬래시로 저장되어 있었다.  
리눅스에서는 역슬래시가 폴더 구분자가 아니기 때문에 전체를 파일 이름 하나로 인식한다.

```python
from pathlib import Path

p = Path("static\\data\\pdf\\manual.pdf")   # 리눅스에서 실행
print(p.parts)
# ('static\\data\\pdf\\manual.pdf',)

p = Path("static\\data\\pdf\\manual.pdf".replace("\\", "/"))
print(p.parts)
# ('static', 'data', 'pdf', 'manual.pdf')
```

# 해결

## 저장할 때

`str(path)` 대신 `as_posix()`를 사용한다. 윈도우에서 실행해도 슬래시로 나온다.

```python
path = Path("static") / "data" / "pdf" / "manual.pdf"

str(path)        # 윈도우 : static\data\pdf\manual.pdf
path.as_posix()  # 윈도우 : static/data/pdf/manual.pdf
```

## 읽을 때

이미 역슬래시로 저장된 데이터가 있으므로 읽을 때도 바꿔준다.

```python
def stored_path(path: str | Path) -> Path:
    return Path(str(path).replace("\\", "/"))
```

다운로드, 이름 변경, 삭제 등 DB 경로를 사용하는 곳이 여러군데라 전부 이 함수를 거치도록 변경했다.  
윈도우는 슬래시 경로도 인식하기 때문에 윈도우에서 실행해도 문제없다.

---
참고  
[1] https://docs.python.org/3/library/pathlib.html
