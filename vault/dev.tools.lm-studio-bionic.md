---
id: qvt7sifiyc8oy37a25f90wo
title: Lm Studio Bionic
desc: ""
updated: 1796906520183
created: 1796906507934
---

# LM Studio / Bionic — 퇴출 기록 & 단점 정리

> 작성일: 2026-12-10 / 퇴출 사유: 2026-12-08 새벽 자동 업데이트 실패로 실행파일 소실, 재설치로도 복구 불가.

## 1. 퇴출을 결정한 사건 (2026-12-08)

- **새벽 01:00, 사용자 모르는 사이에 업데이트가 자동 실행됨**
  - `main.log` 마지막 기록: `Auto install update on quit` → `Bionic-1.2.5-3-win32-x64.exe` 를 `/S`(silent, 무음 무확인) 인자로 **자동 실행**
  - 인스톨러가 중간에 사망 → **`Bionic.exe`가 설치 폴더에서 소실**, 그 뒤에 찍힌 로그 0행
  - 재실행 시 로그 없음, 에러 없음, Windows Security 기록도 **아무도 모르게 조용히 증발**
- **동시에 런타임 소유권 충돌**: `Local inference is changing ownership` × 4건 — LM Studio의 공용 데몬 `lms`와 Bionic이 파일을 두고 경쟁 중
- **재설치로 복구 불가**:
  - 같은 경로·같은 버전의 재설치는 Squirrel이 "이미 설치됨"으로 판단 → **실종 파일은 건너뜀**
  - 실행 시 `Cannot find module ...\main\index.js` 발생 → Electron 쉘(`Bionic.exe`)만 존재, 실제 앱 코드가 없음
  - 실행 시 **에러 다이얼로그 없이 조용히 종료** (사용자 알림 불가)
- **사건의 핵심 구조**: LM Studio 폴더 *내부*에 Bionic이 깔려 있었음(`E:\r\LM Studio\Bionic\`) → 어느 쪽이든 폴더를 sweep하면 상대 파일이 같이 사라지는 취약 구조

## 2. LM Studio — 구조적 단점

### 2.1 설치/데이터 구조: 파편화된 은밀 폴더 5~6곳

| 위치                                                    | 내용                                                                    |
| ------------------------------------------------------- | ----------------------------------------------------------------------- |
| `%LOCALAPPDATA%\Programs\LM Studio\` (또는 사용자 지정) | 프로그램 본체                                                           |
| `%USERPROFILE%\.lmstudio\`                              | **모델·런타임·설정 — 숨김 폴더**, "모델은 설치 폴더에"라는 직관과 다름  |
| `%USERPROFILE%\.lmstudio-home-pointer`                  | 1바이트 포인터                                                          |
| `%APPDATA%\LM Studio\`                                  | 앱 상태·캐시·채팅 이력                                                  |
| `%LOCALAPPDRAW%\lm-studio-updater\`                     | **pending 업데이트 인스톨러가 바로 여기**(12/8 사건의 주범 파일 존재처) |
| `%LOCALAPPDATA%\lm-studio-updates\`                     | 업데이트 임시 파일                                                      |
| `PATH` 환경변수                                         | `lms` CLI 진입점 — **해지설치기가 안 지우며**, 수동 제거 필요           |

→ 어느 한 폴더 정도만 지워도 "사양"이 되고, **프로그램 폴더 하나 보는 것만으로는 시스템 상태가 안 보임**.

### 2.2 해지설치기

- **데이터 폴더(`.lmstudio`)와 PATH 항목을 제거하지 않음** — "무결점 무제거"인 것이 기본값
- 모델 저장 위치를 설치 폴더 안으로 지정하면, **해지설치 시 100GB 모델을 통째로 삭제**하는 버그가 [report됨](https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/508), 0.3.13 이후 차단(설치 금지로 우회)

### 2.3 자동 업데이트 (사건의 직접 원인)

- **앱 자체 자동 업데이트를 끄는 설정이 아예 없음** (러닝타임 확장팩만 토글 존재) — [기능 요청 #2688](https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/2688) 2026-12-01에 open 그대로
- 공식 릴리스 노트(1.2.3)에는 **"백그라운드 다운로드만 하고, 설치 시 확인"**이라고 되어 있으나:
  - `Auto install update on quit` — **앱을 마치는 순간 조용히 `/S`로 설치**까지 진행
  - 42,000명 이상이 한 번에 강제로 1.2.x로 올라간 기록 존재 — "확인"은 신뢰할 수 없음
- 업데이트 실패 시 **사용자에게 아무 알림 없음** (에러 다이얼로그, 로그, 이벤트 뷰어 어느 쪽에도 안 남음)
- 실패한 업데이트 인스톨러가 `pending\`에 **영원히 남아있어서**, 다음 재시작/재설치에서 **같은 실패가 재발**
- 업데이트 실행에 **관리자 권한 필요** — 인스톨러가 권한 부족으로 죽으면 half-install 상태로 남음 (Bionic #1441 패턴)

### 2.4 공유 런타임(`lms`) 구조

- LM Studio와 Bionic이 **같은 `lms` 데몬 + 같은 `.lmstudio` 스토리지**를 공유
- 두 앱이 동시에 열리거나 번갈아 실행될 때 **파일 소유권/핸들 충돌** 반복 보고: [#2485](https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/2485), [#2560](https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/2560), [#2567](https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/2567)
- `lms` 데몬이 백그라운드로 상주 — 프로그램이 "종료된" 것처럼 보여도 **아직 종료 안 된 상태**

## 3. Bionic — 추가 단점 (LM Studio 구조를 상속한 것 포함)

- **Electron 쉘 구조**: `Bionic.exe`는 `resources\app\.webpack-bionic\main\index.js`를 불러와야 하는 껍데기뿐. 업데이트 partial 실패 시 **index.js가 없어도 exe는 있음** → 실행 시 에러/로그 없이 조용히 죽음
- **크래시 시에도 로그를 못 씀**: `Crashpad` 덤프만 남는 케이스가 보고됨 ([#2196](https://github.com/lmstudio-ai/lmstudio-bug-tracker/issues/2196))
- **상태 파일 파괴 시 "Failed to Start LM Studio" 오류로 재불가**: `%USERPROFILE%\.lmstudio\.internal\ui-state\bionic\window-*.json` 이 NUL 바이트로 깨지면 **설치 폴더 자체를 통째로 지워도 안 고침** (#2688 라인)
- **다운로드/업데이트 서버 도메인 2개**(`bionic-updates.lmstudio.ai`, `bionic-installers.lmstudio.ai`)에 의존 — 사용자가 끌 수 있는 토글이 없으므로, 업데이트를 막는 **유일한 방법은 hosts 파일을 직접 고치는 것**
- 에이전트 기능(파일 조작, 브라우저 제어 등)이 쓸모 있음에도 **상위구조가 불안정하면 위험한 기능** — "멀쩡히 잘 쓰고 있었는데"가 실제로 발생한 본인이 바로 그 사례

## 4. 교훈 (다음부터의 기준)

| 원칙                                     | 이번 사례에서 위반된 곳                                                  |
| ---------------------------------------- | ------------------------------------------------------------------------ |
| **자동 업데이트는 끄거나 수동**          | LM Studio 앱 업데이트 토글 없음, `/S` silent install                     |
| **데이터 1개 폴더, 모델 경로 명시 지정** | 모델이 숨김 폴더 `.lmstudio`에, pending 인스톨러가 `lm-studio-updater`에 |
| **재설치가 "완전 복구"를 보장하는 구조** | 같은 버전 재설치는 실종 파일 건너뜀 (Squirrel)                           |
| **에러 시 사용자에게 신호**              | 실행파일 소실 + 로그 0행 + Security 기록 없음                            |
| **주요 앱 2개를 같은 폴더에 중첩 금지**  | `E:\r\LM Studio\Bionic\` 구조                                            |

**대체로 고른 것: Ollama** — 모델은 `~/.ollama/models` 1개 폴더, 경로 `OLLAMA_MODELS`로 명시 변경 가능, 자동 업데이트 없음(수동), 실패 시 알림 있음.

---

필요하면 이 내용을 그대로 파일로 저장해 두세요. 혹시 LM Studio가 다시 필요해질 때(예: 로컬 API서버가)는, **모델 경로를 C:가 아닌 별도 드라이브로 명시 지정 + hosts 기반 업데이트 차단**을 하겠다는 메모를 뒤에 덧붙이는 걸 권장합니다.
