---
layout: blog
study: true
background: orange
category: study
categories: infra/docker
title: "[docker] build context 용량이 클 때 git archive로 빌드하기"
date: 2026-12-22 08:05:00 +0900
tags:
  - infra
  - docker
  - git
---

# 문제

docker build를 실행했는데 `transferring context`에서 넘어가지 않았다.

# 원인

프로젝트 폴더 용량을 확인해보니 git에 올리지 않는 폴더가 44GB였다. 로그랑 테스트 결과 파일도 몇 GB씩 쌓여있었다.

```bash
du -sh .[!.]* * | sort -h | tail
```

docker build는 마지막에 적은 경로(`.`)를 빌드 컨텍스트로 사용하기 때문에, `COPY . .` 를 하면 이 파일들도 전부 전송된다.

# 해결

`.dockerignore`에 추가하는 방법도 있지만 폴더가 새로 생길 때마다 추가해야 한다.  
그래서 git에 커밋된 파일만 따로 꺼내서 빌드했다.

```bash
mkdir -p build-tmp
git archive --format=tar HEAD | tar -x -C build-tmp

docker build --platform linux/amd64 -t my-backend:0.3.1 build-tmp
```

컨텍스트가 63MB로 줄었다.

## git archive

- 지정한 커밋의 파일들을 tar나 zip으로 묶어주는 명령어
- 커밋 안된 파일은 들어가지 않는다. 수정하다 만 파일이 이미지에 들어갈 일이 없다.
- 반대로 커밋을 깜빡하면 수정한 내용이 이미지에 안들어가므로 주의해야 한다.
- `.gitignore`에 있는 폴더도 안들어간다. 앱이 `logs` 폴더를 필요로 하면 따로 만들어 줘야한다.

# 추가) 소스만 바뀌었을 때

라이브러리는 그대로고 소스만 바뀐 경우엔 이전에 배포한 이미지를 베이스로 쓰면 pip install을 건너뛸 수 있다.

```dockerfile
ARG BASE_IMAGE
FROM ${BASE_IMAGE}
COPY . /app
```

```bash
docker build --platform linux/amd64 \
  --build-arg BASE_IMAGE=my-backend:0.3.0 \
  -t my-backend:0.3.1 build-tmp
```

- 소스에서 삭제한 파일은 이전 이미지에 있던게 그대로 남아있다.
- 계속 이렇게 쌓으면 레이어가 늘어나므로 가끔은 처음부터 빌드해 주는게 좋다.

---
참고  
[1] https://docs.docker.com/build/concepts/context/  
[2] https://git-scm.com/docs/git-archive
