---
layout: blog
study: true
category: study
background: blue
categories: [ infra/docker ]
title: "[Infra] 폐쇄망 Docker Compose 제품 하루 운영기 — Node CVE, 빠른 재빌드, 경로 404, rerank 주소"
date: 2026-12-21 10:00:00
tags:
  - infra
  - docker
  - docker-compose
  - nodejs
  - cve
  - vllm
  - rerank
---

# 개요

회사에서 만드는 LLM Agent는 폐쇄망 서버에 Docker Compose로 올라가 있다.
구성은 채팅 백엔드, 문서 관리(Studio), STT/TTS, rerank, MongoDB, Milvus(+ etcd · MinIO), Attu 정도다.
이미지는 사내 레지스트리에 올리고, 서버에서는 제품 저장소를 `git pull` 해서 `docker compose pull/up` 하는 방식이다.

어느 하루에 보안 공지 대응, 배포 두 번, 장애 하나, 설정 정리 하나가 한꺼번에 몰렸다.
하나하나는 작은데 다음에 또 만날 것 같은 함정이 많아서 정리해 둔다.
서버 주소·레지스트리·시스템 이름은 일반화해서 적는다.

---

# 1. Node.js 보안 공지 — "우리 서버에서 Node가 어디 있지?"

정보보안센터에서 Node.js 취약점 공지가 왔다. 해결 버전은 22.24.0 · 24.24.0 · 26.15.0 이상.

우리 제품은 Python 위주라 Node가 없다고 생각했는데, 이미지 안을 보면 얘기가 다르다.
그래서 **떠 있는 모든 컨테이너에서 `node --version`을 찍어** 봤다.

{% raw %}
```bash
for c in $(docker ps --format '{{.Names}}'); do
  v=$(docker exec "$c" sh -c 'command -v node >/dev/null && node --version' 2>/dev/null)
  echo "$c ${v:-none}"
done
```
{% endraw %}

| 컨테이너 | 결과 | 대응 |
|---|---|---|
| attu (Milvus 관리 UI) | v22.23.4 | Node만 교체한 이미지 |
| stt-tts-main | v24.22.1 | 베이스 이미지 올려 재빌드 |
| 다른 팀 MCP 서버 | v22.24.0 | 이미 해결 버전 |
| 나머지 | none | 해당 없음 |

## Attu는 Node만 갈아 끼웠다

Attu는 Milvus 2.4와 맞는 v2.4.12를 써야 해서 Attu 버전을 올릴 수 없었다.
대신 **멀티 스테이지로 패치된 Node 런타임만 복사**했다.

```dockerfile
FROM node:22.24.0-bookworm-slim@sha256:<digest> AS node_runtime
FROM <registry>/zilliz/attu:v2.4.12@sha256:<digest>
COPY --from=node_runtime /usr/local/ /usr/local/
ENV NODE_VERSION=22.24.0
RUN test "$(node --version)" = "v22.24.0"
```

- 베이스 둘 다 **digest로 고정**했다. 태그만 쓰면 나중에 같은 태그가 다른 이미지를 가리킬 수 있다.
- 빌드 안에서 버전을 `test`로 확인해서, 복사가 잘못되면 빌드가 실패하게 했다.
- 태그는 `v2.4.12-node22.24.0`처럼 무엇을 고쳤는지 보이게 붙였다.

## 맥(arm64)에서 빌드할 땐 `--platform`

빌드하는 노트북이 Apple Silicon이고 서버는 x86이다.
`--platform linux/amd64`를 빼먹으면 서버에서 `exec format error`가 난다. 매번 붙인다.

## 며칠 뒤 두 번째 공지 — 이번엔 26.x만

이번엔 26.0.0 ~ 26.15.0만 해당이고 22.x · 24.x는 영향 없다는 공지였다.
앞에서 만든 표가 있으니 확인은 금방 끝났다. 우리 쪽엔 26.x가 없다.
**"어디에 무슨 버전이 있나" 표를 한 번 만들어 두면** 다음 공지는 표만 보면 된다.

---

# 2. 이미지 빠른 재빌드 — 빌드 컨텍스트가 44GB?

백엔드를 다시 빌드하려는데 빌드 컨텍스트 전송이 끝나질 않았다.
작업 폴더를 보니 코딩 에이전트의 작업 사본(`.claude/`)이 44GB, 측정 원자료와 로그가 수 GB였다.
`.dockerignore`로 하나하나 막을 수도 있지만, 더 단순한 방법이 있다.

**커밋된 파일만 꺼내서 빌드한다.**

```bash
git -C backend archive --format=tar HEAD | (mkdir -p build-cb && tar -x -C build-cb)
rm -rf build-cb/measurements && mkdir -p build-cb/logs
docker build --platform linux/amd64 \
  --build-arg BASE_IMAGE=<registry>/chat-backend:<직전 판> \
  -t <registry>/chat-backend:<새 판> build-cb
```

- `git archive HEAD`는 커밋된 것만 나오니 **"배포한 이미지 = 그 커밋"**이 보장된다. 덤으로 로컬에서 고치다 만 파일이 섞여 들어가는 일도 없다.
- 빌드 컨텍스트는 63MB가 됐다.
- 의존성이 그대로면 **직전 배포 이미지를 베이스로** 소스만 얹는다. 폐쇄망이라 pip 설치가 느린데, 이렇게 하면 몇 분이면 끝난다.

---

# 3. Compose 환경변수 우선순위 함정

채팅 백엔드 이미지에는 개발용 `.env`가 같이 들어간다. 그 안에는 측정할 때 쓰는 LLM 프로필이 적혀 있었다.
운영에서는 compose의 `.env`가 덮어쓸 거라고 생각했는데, **compose에 그 키를 안 적으면 이미지 안 값이 그대로 산다.**

우선순위는 이렇다.

```text
compose 의 environment:  >  env_file  >  이미지 안 .env (앱이 직접 읽는 파일)
```

그래서 운영에서 꼭 정해야 하는 값(LLM 프로필, DB 이름 등)은 compose `.env`에 **명시적으로** 적는다.

배포 전에는 서버와 같은 값으로 compose를 펼쳐서 실제로 들어갈 값을 본다.

```bash
docker compose --env-file compose/.env -f compose/docker-compose.yaml \
  config --format json | jq '.services["chat-backend"].environment'
```

## 스모크 테스트는 운영 DB에 안 닿게

펼친 환경변수로 이미지를 로컬에서 띄워 보되, **DB 호스트만 `127.0.0.1`로 바꿔서** 운영 DB에 절대 안 닿게 한다.
앱이 시작할 때 DB를 기다리는 구조면 서버가 안 뜨니까, 그땐 컨테이너 안에서 `import main` 해서 라우트 수만 확인한다.

---

# 4. "PDF가 안 열려요" — 윈도에서 올린 파일의 역슬래시

문서 참조를 누르면 `Failed to load PDF`가 뜬다는 연락이 왔다.
서버에 파일은 있었다. 그런데 DB에 적힌 파일 경로가 이랬다.

```text
static\data\<app_id>\pdf\manual.pdf
```

**윈도에서 돌던 문서 서비스로 올린 문서**라서 경로가 역슬래시로 저장돼 있었다.
리눅스에서 `Path("static\\data\\...")`는 폴더가 아니라 **이름에 역슬래시가 든 파일 하나**로 읽힌다. 당연히 없다고 404.

대응은 두 단계로 했다.

1. **당장:** 그 문서 한 줄의 경로를 슬래시로 고쳤다. 운영 DB라 고치기 전 줄을 파일로 백업해 두고 고쳤다.
2. **재발 방지:** 경로 규칙을 함수 하나로 모았다.

```python
def stored_path(path: str | Path) -> Path:
    """DB 에 적힌 파일 경로를 이 OS 의 경로로.
    저장은 늘 슬래시로 하고(as_posix), 읽을 때도 역슬래시를 슬래시로 바꿔 연다."""
    return Path(str(path).replace("\\", "/"))
```

저장할 때는 `as_posix()`로 늘 슬래시, 읽을 때는 `stored_path()`를 거친다.
다운로드·이름 바꾸기·삭제·청크 나누기·이미지 보기가 전부 이 함수 하나를 거치게 했다. 한 곳만 고치면 다른 곳에서 또 터진다.

---

# 5. rerank 주소 — "사내 GPU 게이트웨이에 rerank가 있는데 왜 안 써?"

문서 검색은 벡터 검색으로 후보를 뽑고 rerank로 다시 순위를 매긴다.
지금까지는 compose 안의 **CPU rerank 컨테이너**를 썼다.

그런데 LLM과 임베딩은 이미 **사내 GPU 게이트웨이(vLLM)**를 쓰고 있었고, 거기에 rerank 모델(bge-reranker-v2-m3)도 같이 떠 있었다.
같은 질문으로 둘 다 불러 보니 점수가 같았다(0.9174 vs 0.9175). 그럼 게이트웨이를 쓰면 된다.

## 설정만 바꾸면 될 줄 알았는데

rerank 설정만 이렇게 생겼었다.

```python
return f"http://{host}:{port}{path}"   # 앞의 http:// 가 코드에 박혀 있다
```

게이트웨이는 `https://`다. `.env`에서 바꿀 수 있는 건 HOST와 PORT뿐이라 어떻게 넣어도 안 닿는다.

| 부른 주소 | 결과 |
|---|---|
| `http://<gw>:80/v1/score` | 308 (https로 가라는 응답, 클라이언트가 안 따라감) |
| `http://<gw>:443/v1/score` | 400 (https 자리에 http로 말함) |
| `https://<gw>/v1/score` | 200 |

## LLM·임베딩과 같은 꼴로 통일

LLM과 임베딩 설정은 처음부터 **전체 주소 하나**(`BASE_URL=https://<gw>/v1`)를 받는다.
rerank만 옛 CPU 서버 시절의 HOST + PORT였던 것이다. 그래서 rerank도 똑같이 맞췄다.

```bash
# 종류 + 전체 주소. 주소는 이미 있는 게이트웨이 값을 그대로 가져다 쓴다
RERANK_API=vllm                         # vllm → …/v1 + /score, legacy → 서버 주소 + /rerank
RERANK_BASE_URL=${GATEWAY_URL}/v1
```

- HOST · PORT는 지웠다. 주소를 적는 칸이 두 가지면 어느 게 쓰이는지 헷갈린다.
- compose의 `--env-file`은 `.env` 안에서 `${다른_변수}` 치환이 된다. 게이트웨이 주소를 한 번만 적어 두면 된다.
- 되돌릴 땐 `RERANK_API=legacy`, `RERANK_BASE_URL=http://rerank:8000`이면 CPU 컨테이너로 돌아간다.

## 이미지와 설정은 같이 올리고 같이 내린다

여기서 제일 조심한 건 순서다.
옛 이미지는 `RERANK_BASE_URL`을 모른다. 새 `.env`만 먼저 올라가면 옛 이미지가 CPU 컨테이너에 `/v1/score`를 불러서 **문서 검색이 깨진다.**
그래서 제품 저장소 커밋 하나에 "이미지 태그 + 설정"을 같이 넣고, 되돌릴 때도 `.env` 백업 하나로 둘 다 돌아가게 했다.

---

# 6. 서버 반영은 늘 같은 몇 줄

서버에서는 매번 이 순서다.

```bash
git status -s                                   # 서버에서 손으로 고친 게 있는지 먼저
cp compose/.env compose/.env.bak-$(date +%Y%m%d-%H%M)
git pull --ff-only
C="docker compose --env-file compose/.env -f compose/docker-compose.yaml"
$C pull chat-backend studio
$C up -d --no-deps --force-recreate chat-backend studio
$C logs --tail=80 chat-backend
```

- `--ff-only`로 서버에서 몰래 생긴 변경과 꼬이지 않게 한다.
- `--no-deps`로 고친 서비스만 다시 띄운다. DB까지 재시작할 이유가 없다.
- 이미지 버전은 `images.lock` 파일과 compose 기본값, `.env` 세 곳에 같이 적고 같이 올린다.

---

# 마무리

하루에 몰린 일들을 돌아보면 결국 같은 얘기다.

- **표를 만들어 둔다.** 어느 컨테이너에 Node가 몇 버전인지 알면 보안 공지는 5분이면 끝난다.
- **커밋 = 이미지.** `git archive HEAD`로 빌드하면 "서버에 뭐가 올라가 있지?"를 커밋으로 답할 수 있다.
- **규칙은 한 곳에.** 경로 규칙은 함수 하나, 외부 서버 주소는 `BASE_URL` 하나.
- **같이 바뀌는 건 같이 올린다.** 이미지와 그 이미지가 읽는 설정은 한 커밋, 한 백업으로 묶는다.
