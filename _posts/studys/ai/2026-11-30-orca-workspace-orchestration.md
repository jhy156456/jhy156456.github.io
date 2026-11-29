---
layout: blog
study: true
category: study
background: blue
categories: [ ai ]
title: "[AI] Orca 워크스페이스·워크트리·멀티 에이전트 오케스트레이션 정리"
date: 2026-11-30 08:25:00
tags:
  - ai
  - orca
  - claude-code
  - codex
  - antigravity
  - worktree
  - orchestration
---

# 개요

Claude Code, Codex, Antigravity 같은 코딩 에이전트를 Orca 안에서 함께 쓰다 보면 **프로젝트, 프로젝트 그룹, 워크스페이스, 작업트리(워크트리), 세션, 오케스트레이션, 서브에이전트** 같은 용어가 한꺼번에 쏟아져서 꽤 헷갈린다.

직접 쓰면서 헷갈렸던 구조와 복구 방법, 멀티 에이전트 라우팅 원칙, 그리고 사내망 SSL 프록시 환경에서 Orca Relay 인증서 문제를 잡았던 과정까지 한 번에 정리해 둔다.

---

# 1. Orca 사이드바 구조와 용어 정리

## 3단 계층으로 보기

Orca 구조는 아래처럼 보면 단순하다.

```text
프로젝트 그룹 (Project Group)        ← 여러 Git 레포를 묶은 상위 폴더
 └─ 프로젝트 (Project / Repo)        ← 등록된 Git 저장소 또는 일반 폴더
     └─ 워크스페이스 / 작업트리       ← 사이드바의 작업 항목 1줄 (폴더 경로 + 탭·상태 세트)
         └─ 세션 (Session / Agent)   ← 그 안에서 연 AI 대화 창 또는 터미널
```

## 워크스페이스 = 작업트리 = 워크트리

Orca UI에서 제일 헷갈리는 부분이 **워크스페이스(Workspace)**와 **작업트리(Worktree)**다.

- 실제로 Orca 내부에서는 둘을 사실상 같은 작업 단위로 취급한다(터미널 환경변수에서도 `ORCA_WORKTREE_ID`와 `ORCA_WORKSPACE_ID`에 동일한 값이 들어간다).
- 다만 어디서 생성하느냐에 따라 UI 이름이 다르게 뜬다.
  - **Git 레포** 아래에서 `+`를 누르면 → Git `worktree` 기능을 쓰므로 **작업트리(워크트리)**
  - **프로젝트 그룹 / 일반 폴더** 아래에서 `+`를 누르면 → Git 브랜치가 없으므로 **워크스페이스** (`folder-workspace`)

즉, **사이드바에서 작업 공간 1줄을 의미하는 같은 단위**라고 보면 된다.
각 워크스페이스 1줄에는 아래 항목들이 세트로 묶인다.

1. 작업 디렉토리 경로 1개 (특정 Git 브랜치 체크아웃 또는 일반 폴더)
2. 그 안에서 열어둔 에이전트/터미널 탭, 브라우저 탭
3. 작업 상태(`in-progress` 등), 메모, 감지된 포트 정보

## Git 워크트리와 `~/orca/workspaces/...` 폴더

보통 Git 저장소 폴더 1개에는 한 번에 브랜치 1개만 체크아웃할 수 있다. 다른 브랜치로 가려면 작업하던 내용을 치워야(`stash` 등) 한다.

`git worktree`는 **`.git` 히스토리 저장소는 하나를 공유하면서, 디스크에 체크아웃 폴더만 하나 더 파서 다른 브랜치를 동시에 열어두는 Git 기본 기능**이다.

Orca에서 새 작업트리를 만들거나 별도 worktree로 워커를 띄우면, 기존 본진 폴더를 건드리지 않기 위해 아래 경로에 분신 폴더를 자동으로 만들어 준다.

```text
~/orca/workspaces/<repo-name>/<랜덤-별명>
```

- 원래 `git clone` 해둔 본진 폴더(`isMainWorktree: true`)는 현재 체크아웃된 브랜치 이름이 자동으로 표시 이름으로 붙는다.
- 새로 만든 작업트리는 별도 브랜치와 별도 폴더를 가지므로, 서로 파일 수정이 충돌하지 않고 병렬 작업이 가능하다.
- **주의할 점**: `git worktree`는 Git에 커밋된 파일 기준으로 체크아웃된다. `CLAUDE.md`나 `.env`처럼 Git에 추적되지 않는(untracked) 파일은 새 worktree에 자동으로 따라가지 않는다.

## 기본 워크스페이스 자동 생성과 브랜치명 표시

폴더를 지정해 프로젝트를 등록하면 **원본 폴더(`isMainWorktree: true`)를 가리키는 기본 워크스페이스 1개가 자동으로 생긴다.** (Git 저장소가 아닌 일반 폴더를 등록해도 동일하게 1개가 생성된다.)

이때 사이드바에 브랜치명이 뜨는 것은 워크스페이스가 곧 브랜치여서가 아니라, **이름을 따로 지정하지 않았을 때 Orca가 붙이는 기본 이름표 규칙** 때문이다.

- **Git 저장소**: 현재 해당 폴더에 체크아웃돼 있는 **브랜치명** (`git checkout`으로 브랜치를 바꾸면 표시 이름도 자동으로 따라 바뀐다)
- **일반 폴더**: 브랜치가 없으므로 폴더 이름 그대로 표시
- **고정 이름**: 워크스페이스 이름을 직접 변경하면 브랜치명 대신 지정한 이름이 유지됨

## 터미널에 직접 `codex` 실행 vs 새 작업트리 > 에이전트 설정

자동 생성된 기본 워크스페이스의 터미널을 열고 `codex`나 `claude`를 직접 실행해도, Orca 터미널에는 이미 `ORCA_AGENT_HOOK_*` 환경변수가 들어가 있어 **사이드바의 `working`/`done` 상태 표시와 `orca agent list` 추적은 동일하게 연동된다.**

다만 UI에서 **"새 작업트리(워크스페이스) 만들기 > 에이전트 설정"**으로 띄우는 것과는 3가지 차이가 있다.

| 구분 | 기본 터미널에 `codex` 직접 실행 | 새 작업트리 > 에이전트 설정 |
|---|---|---|
| **폴더·브랜치** | 원본 폴더의 현재 브랜치에서 바로 실행 | `~/orca/workspaces/...`에 격리된 새 브랜치·폴더 생성 후 실행 |
| **화면 형태** | 항상 터미널 CLI(TUI)로 실행 | Orca 설정(Chat \| CLI)에 맞춰 네이티브 Chat 또는 터미널로 실행 |
| **초기 런치 연동** | 셸에서 바로 실행 (첫 질문 기반 이름 자동 변경 없음) | 초기 프롬프트·모델/계정 옵션 전달 및 첫 메시지 기준 자동 이름 변경 지원 |

따라서 본진 폴더에서 바로 작업할 때는 터미널에 직접 실행해도 충분하고, 원본 브랜치를 건드리지 않고 격리해서 병렬로 돌리고 싶을 때만 새 작업트리로 생성하면 된다.

## 사이드바에서 프로젝트를 실수로 지웠을 때

사이드바에서 Git 프로젝트 연결을 제거해도 **디스크의 실제 폴더, 코드 변경사항, 에이전트 대화 기록은 삭제되지 않는다.** Orca의 등록 목록에서만 빠질 뿐이다.

다시 복구하려면:

```bash
# 1. 프로젝트 경로 다시 등록
orca repo add --path /abs/path/to/repo --json

# 2. 기존 worktree(~/orca/workspaces/...)까지 다시 보이게 설정
orca repo set --repo name:<repo-name> --external-worktree-visibility show --json

# 3. 예전 Claude 세션 기록 찾아서 이어 열기
orca search "<기억나는-대화-키워드>" --limit 5 --json
claude --resume '<session-id>'
```

*(참고: 프로젝트 그룹 소속은 `orca repo add`만으로는 자동 복구되지 않으므로 사이드바에서 드래그해 그룹 안으로 다시 넣어주면 된다.)*

---

# 2. 세션을 어디서 띄우느냐가 왜 중요한가

단순 질문이나 문서 공부만 할 때는 어디서 세션을 열어도 크게 상관없다. 하지만 실제 코딩이나 오케스트레이션을 돌릴 때는 **세션을 띄운 위치**에 따라 4가지가 달라진다.

| 구분 | 상위 그룹 폴더(`folder-workspace`) | 개별 Git 레포 워크스페이스 |
|---|---|---|
| **규칙 파일 자동 로딩** | 하위 레포 안의 `AGENTS.md`/`CLAUDE.md`가 시작 시 자동 로드되지 않을 수 있음 | 해당 레포 루트의 규칙 문서를 시작과 동시에 읽음 |
| **다중 레포 탐색** | 백엔드·프론트 등 여러 레포를 한 번에 오가며 보기 좋음 | 해당 레포 1개에 집중 |
| **새 worktree 생성** | Git 레포가 아니므로 `--repo`를 명시해야 함 | 현재 레포 기준으로 바로 생성 |
| **포트 스캔 (`orca ports`)** | 폴더 워크스페이스에 자동 귀속되지 않아 `--all` 필요 | 해당 워크스페이스 소속 포트 자동 매핑 |

따라서:
- 여러 레포를 아우르는 파악·설계·정리는 상위 그룹 워크스페이스에서,
- 특정 레포의 집중 구현·테스트·오케스트레이션은 해당 레포 워크스페이스에서 여는 편이 깔끔하다.

---

# 3. 자체 서브에이전트 vs Orca 워커 오케스트레이션

Claude Code, Codex, Antigravity 모두 자기 세션 안에서 **자체 서브에이전트**를 띄울 수 있다. 그렇기 때문에 "무조건 Orca 워커를 띄우는 것"보다 **언제 자체 서브에이전트를 쓰고, 언제 Orca 워커를 쓸지** 경계를 정해두는 것이 훨씬 효율적이다.

## 구분 기준: "다른 모델·독립 환경이 필요한가"

Anthropic의 *Building Effective Agents* 등 멀티 에이전트 아키텍처 가이드에서도 공통으로 강조하는 핵심은 **분할할수록 토큰 비용과 조율 오버헤드가 커진다**는 점이다.

| 작업 성격 | 추천 방식 | 이유 |
|---|---|---|
| 같은 모델로 끝나는 병렬 검색·조사·독립 구현 | **자체 서브에이전트** | 가볍고, 메인 컨텍스트만 보호하며, Orca 사이드바가 지저분해지지 않음 (필요 시 worktree 격리 옵션 활용) |
| **다른 회사 모델의 교차 리뷰** (예: Claude → Codex 리뷰) | **Orca 워커** (`worker-start`) | 단일 모델의 확증 편향·블라인드 스팟 보완 |
| **별도 DB·포트·서버**를 띄워 같은 시각에 비교 측정 | **Orca 워커 + 별도 worktree** | 순차 측정 대신 환경 격리 후 동시 비교 |
| **긴 로그 읽기·반복 테스트 실행**으로 메인 모델 토큰 절약 | **Orca 워커** (저비용/빠른 모델) | 요약 결과만 받아 메인 세션 한도와 컨텍스트 절약 |
| 사용자가 **UI 탭으로 직접 보며 이어받을 작업** | **Orca 워커 (`--keep-open`)** 또는 **Handoff** | 독립된 Orca 워크스페이스/탭 유지 |

## Orchestration vs Handoff

Orca에서 다른 에이전트를 부르는 흐름은 결과를 다시 돌려받을지에 따라 두 갈래로 나뉜다.

1. **결과를 다시 받아야 할 때 → Orchestration (`worker-start`)**
   - 오케스트레이터(리드)가 `orca orchestration worker-start`로 워커를 띄운다.
   - `sleep` 같은 폴링 루프를 돌지 않고 턴을 종료해 대기하면, 워커가 질문(`ask`)하거나 완료(`worker_done`)할 때 Orca가 오케스트레이터를 깨워준다.
   - 추가 지시는 터미널에 직접 타이핑하지 않고 `orca orchestration send --to dispatch:<id>` 메일로 보낸다.

2. **결과 안 받고 작업만 넘길 때 → Handoff**
   - 별도 `Run`이나 `Task`를 만들지 않고 새 워크트리에 에이전트를 띄워 넘기고 끝낸다.
   - `orca worktree create --name <task> --no-parent --agent codex --prompt "<지시>" --json`

## 실전 멀티 에이전트 운영 팁

- **구현자 ≠ 리뷰어 + 추론 과정 숨기기**: 코드를 짠 모델에게 같은 맥락으로 리뷰를 맡기면 자기 코드를 합리화하기 쉽다. 교차 리뷰 워커를 띄울 때는 "왜 이렇게 고쳤는지" 해설을 넘기지 말고 **요구사항 + 변경 diff + 규칙 문서 경로**만 넘기는 편이 버그를 더 잘 잡는다.
- **지시서(Spec) 자립성**: 워커와 서브에이전트는 리드의 대화 내역을 전혀 모른다. 규칙 문서 절대경로, 금지사항(임의 커밋 금지, 운영 DB/포트 금지 등), 수정 가능 범위, 완료 증거를 지시서에 명시해야 한다. (특히 Codex·Antigravity는 `CLAUDE.md`를 읽지 않으므로 `AGENTS.md` 등 공통 규칙 경로를 직접 적어야 한다.)
- **재귀 위임 가드레일**: 워커로 나간 에이전트도 자체 서브에이전트를 띄울 수 있으므로, 단순 실행·토큰 절약 목적 워커에는 *"추가 Orca 워커 생성 금지, 불필요한 서브에이전트 남발 금지"*를 명시하는 편이 안전하다.
- **짧은 영수증(Receipt) 보고**: 워커가 긴 로그 원문을 그대로 토해내면 오케스트레이터의 컨텍스트가 빠르게 망가진다. *결론 · 변경 파일 · 실행한 검증 명령과 결과 · 남은 리스크*만 짧게 보고하도록 고정한다.

---

# 4. 자주 쓰는 Orca CLI 요약

```bash
# 현재 등록 상태 확인
orca project list --json
orca repo list --json
orca worktree ps --json          # folder-workspace 포함 전체 워크스페이스 확인
orca worktree current --json     # 현재 디렉토리가 속한 워크스페이스 확인

# 설치된 에이전트 및 실행 중인 세션 확인
orca agent installed --json
orca agent list --json
orca search "검색어" --json       # 로컬 호스트의 에이전트 세션 전문 검색

# 워커 실행 및 통신
orca orchestration worker-start --environment local --agent codex --worktree current --spec "..."
orca orchestration send --to dispatch:<dispatch_id> --subject "<제목>" --body "<내용>" --json
orca orchestration worker-read --dispatch <dispatch_id>
```

---

# 5. 사내망에서 Orca Relay 연결이 안 될 때 (SSL 프록시 인증서)

사내 보안 환경에서 일반 브라우저나 `curl`로는 외부 인터넷이 잘 되는데, **Orca Relay 연결만 실패하는 경우**가 있다.

## 원인 진단

1. 먼저 Orca의 Relay region 설정 파일(`~/Library/Application Support/orca/orca-relay-region-preference.json`)에 적힌 엔드포인트(`relay.onorca.dev`, `asia-east2.relay.onorca.dev` 등)로 `curl -Iv`를 찍어본다.
2. 응답은 오는데 서버 인증서 발급자(`issuer`)가 사내 SSL 복호화 솔루션(예: `Somansa Root CA` 등 사설 루트 CA)으로 바뀌어 있다면 망 차단이 아니라 **인증서 신뢰 문제**다.
3. `curl`이나 macOS 브라우저는 시스템 키체인을 참조해서 통과하지만, **Orca(Electron 기반) 내부 Node 런타임은 내장 루트 인증서 목록만 보기 때문에** 아래 오류로 연결을 거부한다.

```text
Error: self signed certificate in certificate chain
code: 'SELF_SIGNED_CERT_IN_CHAIN'
```

실제로 Orca 바이너리의 Node 런타임(`ELECTRON_RUN_AS_NODE=1`)으로 직접 테스트해 보면 재현된다.

```bash
ELECTRON_RUN_AS_NODE=1 "/Applications/Orca.app/Contents/MacOS/Orca" \
  -e "fetch('https://relay.onorca.dev/').then(r=>console.log(r.status)).catch(console.error)"
```

## 해결 방법 (`NODE_EXTRA_CA_CERTS`)

`NODE_TLS_REJECT_UNAUTHORIZED=0`으로 검증 자체를 끄는 것은 보안상 위험하므로, **시스템 키체인에 있는 사설 루트 CA 공개 인증서만 추출해서 Node 런타임에 추가로 신뢰시키는 방식**이 정석이다.

```bash
# 1. macOS 시스템 키체인에서 사설 루트 CA 공개 인증서(.pem) 추출
mkdir -p ~/.config/certs
security find-certificate -c "<사설-루트-CA-이름>" -p /Library/Keychains/System.keychain \
  > ~/.config/certs/corporate-root-ca.pem

# 2. Orca 런타임으로 TLS 통과 검증
NODE_EXTRA_CA_CERTS="$HOME/.config/certs/corporate-root-ca.pem" \
ELECTRON_RUN_AS_NODE=1 "/Applications/Orca.app/Contents/MacOS/Orca" \
  -e "fetch('https://relay.onorca.dev/').then(r=>console.log('status:', r.status)).catch(console.error)"

# 3. GUI 앱에 환경변수 적용 후 Orca 완전 종료(Cmd + Q) → 재실행
launchctl setenv NODE_EXTRA_CA_CERTS "$HOME/.config/certs/corporate-root-ca.pem"
```

*(참고: `launchctl setenv`는 재부팅하면 초기화되므로, 영구 적용이 필요하면 로그인 시 `launchctl setenv`를 실행하는 `LaunchAgent` plist를 등록해 두면 된다.)*
