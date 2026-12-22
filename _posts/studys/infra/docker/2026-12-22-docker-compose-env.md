---
layout: blog
study: true
background: orange
category: study
categories: infra/docker
title: "[docker] .env vs env_file vs environment"
date: 2026-12-22 08:10:00 +0900
tags:
  - infra
  - docker
  - docker-compose
  - env
---

# [docker] .env vs env_file vs environment

docker compose에서 환경변수를 넣는 방법이 여러개라 헷갈려서 정리

## .env

- `docker-compose.yml` 안의 `${변수}` 를 채우는 용도
- 여기에 적었다고 컨테이너 안에 자동으로 들어가지 않는다.
- 기본으로 프로젝트 폴더의 `.env`를 읽고, 다른 파일을 쓰려면 `--env-file` 옵션을 사용한다.

## env_file

- 파일 안에 있는 변수들을 컨테이너에 그대로 넣어준다.
- 변수가 많을 때 사용

## environment

- compose 파일에 직접 적은 변수를 컨테이너에 넣어준다.
- `env_file`과 이름이 겹치면 `environment` 값이 사용된다.

## 예제

`.env`

```env
A=from_dotenv
B=from_dotenv
```

`app.env`

```env
B=from_env_file
C=from_env_file
```

`docker-compose.yml`

```yaml
services:
  app:
    image: alpine
    env_file: [app.env]
    environment:
      A: ${A}
      C: from_environment
      D: ${D}
      E: ${E:-default}
```

`docker compose config` 를 실행하면 실제로 들어가는 값을 볼 수 있다.

```yaml
environment:
  A: from_dotenv
  B: from_env_file
  C: from_environment
  D: ""
  E: default
```

- A : `.env` 값이 `${A}` 자리에 들어갔다.
- B : `.env`에도 있지만 compose에서 `${B}`를 쓰지 않았기 때문에 `env_file` 값이 들어갔다.
- C : `env_file`보다 `environment`가 우선이다.
- D : 어디에도 없으면 빈 문자열이 들어간다. 변수가 없는 것과 다르다!
- E : `:-` 뒤에 기본값을 적을 수 있다.

## 우선순위

1. `docker compose run -e`
2. `environment`
3. `env_file`
4. Dockerfile의 `ENV`

## 주의할 점 (이미지 안에 .env가 있는 경우)

파이썬에서 `load_dotenv()` 나 pydantic settings로 `.env`를 읽는 경우, 이미지를 만들 때 개발용 `.env`가 같이 들어가는 경우가 있다.

- 환경변수가 있으면 환경변수를 쓰고, 없으면 이미지 안의 `.env` 값을 쓴다.
- 따라서 compose에 안적은 변수는 개발용 값으로 실행된다. 오류도 안난다.

운영에서 꼭 맞아야하는 값(DB 이름, LLM 주소 등)은 compose에 전부 적어주고, 배포 전에 `config`로 확인한다.

```bash
docker compose --env-file .env config --format json | jq '.services["app"].environment'
```

비밀번호도 그대로 출력되므로 결과를 어디 붙여넣을 땐 조심해야 한다.

---
참고  
[1] https://docs.docker.com/compose/how-tos/environment-variables/envvars-precedence/  
[2] https://docs.docker.com/compose/how-tos/environment-variables/set-environment-variables/
