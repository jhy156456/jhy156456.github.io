---
layout: blog
study: true
background: orange
category: study
categories: infra/docker
title: "[docker] 이미지에서 node 버전만 교체하기 (attu, node CVE)"
date: 2026-12-22 08:00:00 +0900
redirect_from:
  - /2026/12/21/closed-network-compose-ops.html
tags:
  - infra
  - docker
  - nodejs
  - cve
  - attu
---

# 문제

Node.js 보안 취약점(CVE-2026-143941, 143942, 143943, 143948) 조치 요청을 받았다.  
조치 버전은 22.24.0, 24.24.0, 26.15.0 이상이다.

서비스는 파이썬이라 해당 없는 줄 알았는데 docker로 같이 띄워놓은 이미지 안에 node가 들어있었다.

# 확인

실행중인 컨테이너를 돌면서 node 버전을 출력한다.

{% raw %}
```bash
for c in $(docker ps --format '{{.Names}}'); do
  printf '%s: ' "$c"
  docker exec "$c" sh -c 'command -v node >/dev/null && node --version || echo none' 2>/dev/null || echo "sh 없음"
done
```
{% endraw %}

- attu(milvus 관리 화면) : v22.23.4 -> 조치 필요
- 프론트 : v24.22.1 -> 조치 필요

# 해결

프론트는 직접 빌드하는 이미지라 베이스 이미지 버전만 올려서 다시 빌드했다.

문제는 attu인데, milvus 2.4 버전에 맞춰 attu도 v2.4.12를 써야해서 attu 버전을 올릴 수가 없었다.  
그래서 attu는 그대로 두고 node만 새 버전으로 덮어썼다.

```dockerfile
FROM node:22.24.0-bookworm-slim AS node_runtime

FROM zilliz/attu:v2.4.12
COPY --from=node_runtime /usr/local/ /usr/local/
ENV NODE_VERSION=22.24.0
RUN test "$(node --version)" = "v22.24.0"
```

- 두 이미지의 OS가 같아야 한다. 여기서는 둘 다 debian bookworm이다. alpine 이미지에서 복사해오면 libc가 달라서 실행이 안된다.
- 메이저 버전은 그대로 22를 사용했다.
- 마지막 `test`는 버전이 다르면 빌드가 실패하도록 넣었다.
- 실제로는 태그 뒤에 `@sha256:...` 까지 붙여서 이미지를 고정했다. 같은 태그라도 나중에 내용이 바뀔 수 있다.

## 빌드

맥(m1 이상)에서 빌드해서 x86 서버에 올릴 때는 `--platform`을 꼭 넣어야 한다.  
안넣으면 서버에서 `exec format error`가 발생한다.

```bash
docker build --platform linux/amd64 -t attu:v2.4.12-node22.24.0 -f attu.Dockerfile .
```

---
참고  
[1] https://nodejs.org/en/blog/vulnerability/december-2026-security-releases  
[2] https://docs.docker.com/build/building/multi-stage/  
[3] https://docs.docker.com/build/building/multi-platform/
