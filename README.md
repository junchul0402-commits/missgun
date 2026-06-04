# 사라진 총기, 숨겨진 진실

> 한국형 심리추리 방탈출 · VHS 심리 스릴러 · 수사형 내러티브 게임
>
> 2026년 5월 7일, 어느 군부대 생활관. 야간 당직병이 총기 보관함의 자물쇠가 잠겨 있지 않은 것을 발견한다. 거치대 한 칸이 비어 있다. 외부 침입 흔적은 없다.
> 그러나 그는 보고하지 않는다.

---

## 게임 시작

[index.html](index.html) 을 더블클릭하거나 브라우저로 열면 됩니다.

> Chrome / Firefox / Edge 권장. 사파리도 동작.

---

## 전체 구조

```
outputs/
├── index.html              ★ 메인 페이지 (시작 지점)
├── scene-b0.html           B0 · 총기 보관함 복도 (MQ0 + SQ01)
├── scene-b1.html           B1 · 생활관 (SQ02 + SQ03 + 카이사르 + NPC 대화)
├── scene-b2.html           B2 · 김지우 선반 (SQ04)
├── scene-b3.html           B3 · 이종혁 사물함 + 복도 (SQ05 + 카이사르 + NPC 대화)
├── scene-final.html        FINAL · 매트릭스 + 3인 지목 + 엔딩
├── assets/
│   ├── bg_corridor_loop.mp4   메인 페이지 배경 영상
│   └── sfx/                   (옵션) 사운드 효과 파일
├── design/                 게임 설계 문서
├── instruction.md          마스터 지침서
├── skill.md                작업 가이드
└── decision.log            모든 결정 기록
```

게임 진행 순서:
```
index → scene-b0 → scene-b1
                      ├─→ scene-b2 → scene-b1
                      └─→ scene-b3 → scene-b1 → scene-final → index
```

상태는 `localStorage` 키 `mr_game_state` 에 저장. 모든 씬이 공유.

---

## 조작

| 키 | 동작 |
|---|---|
| 마우스 | 손전등 / 조준점 이동 |
| 좌클릭 | 핫스팟 조사 |
| F | 손전등 ON/OFF |
| N | 수첩 토글 |
| ESC | 모달 닫기 |

---

## 엔딩 6종

| 엔딩 | 트리거 |
|------|--------|
| END_HIDDEN | 이준철 지목 + 매트릭스 재구성 + 7단서 + 공감 대화 (aggression < 3) |
| END_TRUE | 이준철 지목 (히든 조건 미충족) |
| END_WRONG_JH | 이종혁 지목 |
| END_WRONG_JW | 김지우 지목 |
| END_REPORT | B0 에서 즉시 무전 보고 |
| END_CAUGHT | dangerLevel ≥ 5 (어느 씬에서든 자동) |

---

## 외부 공유 — 배포 가이드

게임은 **단일 정적 HTML 파일들**로 구성되어 어디서든 호스팅 가능.
가장 쉬운 두 가지 방법:

### 방법 ① Netlify Drop (가장 빠름 — 5분)

1. 브라우저로 https://app.netlify.com/drop 접속
2. 무료 계정 가입 (이메일만)
3. `outputs/` 폴더 **통째로** 드래그&드롭 (또는 zip 후 업로드)
4. 자동으로 `https://xxxx.netlify.app/` URL 발급
5. 그 URL을 친구·과제 제출에 사용

장점: 가장 빠름, 영구 URL
단점: 무료 계정 가입 필요

### 방법 ② GitHub Pages (영구 무료)

1. https://github.com 가입 → 새 repository 생성 (`Public` 으로)
2. `outputs/` 폴더 안의 파일들 **전부** 업로드 (Add file → Upload files → 드래그)
3. 업로드 후 `Settings` → 좌측 `Pages` 메뉴
4. `Source: Deploy from a branch` 선택, `Branch: main / (root)` → `Save`
5. 1–3분 후 같은 페이지를 새로고침하면 `https://<id>.github.io/<repo>/` URL 표시
6. 그 URL을 공유

장점: 영구 무료, 안정적
단점: GitHub 계정 + 첫 사용 시 학습 필요

### 방법 ③ 단일 파일 직접 공유

- `index.html` 한 파일을 카톡·이메일로 보냄
- 받는 사람이 다운로드 후 더블클릭
- 단점: 배경 영상이 외부 파일이라 전이 영상이 빠짐. `assets/` 폴더도 함께 줘야 완전 동작
- 가장 단순한 방법

---

## 사운드 (옵션)

사운드 자산은 미제공 상태. 파일을 추가하면 자동 재생됩니다.

`outputs/assets/sfx/` 폴더를 만들고 아래 파일명으로 mp3/ogg 를 넣으면 됨:

| 파일명 | 트리거 |
|--------|--------|
| `clue.mp3` | 단서 획득 차임 |
| `door.mp3` | 문 열림 |
| `keypad-wrong.mp3` | 키패드 오답 (금속음) |
| `keypad-right.mp3` | 키패드 정답 (잠금 해제) |
| `vent.mp3` | 환풍구 덮개 |
| `light-reveal.mp3` | 비상등 점등 (LIGHT_REVEAL) |
| `dialog-open.mp3` | 대화 시작 |
| `match.mp3` | 비교 / 매트릭스 정답 |
| `caesar-decode.mp3` | 카이사르 해독 |
| `caught.mp3` | END_CAUGHT |
| `ending.mp3` | 엔딩 페이드 |
| `click.mp3` | 모든 클릭 UI 피드백 (짧고 작게, 권장 길이 50–100 ms) |
| `ambient.mp3` | 미스터리 BGM — 사용자 첫 클릭/키 후 자동 루프 시작 (전 씬 공통) |

함수 `playSound(name, volume)` 가 `assets/sfx/{name}.mp3` 를 찾아 재생. 파일이 없으면 조용히 무시.
BGM(ambient.mp3) 는 브라우저 autoplay 정책으로 사용자 첫 상호작용 직후 시작되며, 모든 씬에서 동일 트랙이 연속 재생됩니다.
권장 분위기 키워드 — *low drone · sparse piano · vinyl crackle · cold·tape-warped*.

---

## 참고

- 전체 설계 문서: `design/` 폴더
- 사건 시나리오 마스터: `instruction.md`
- 작업 기록: `decision.log`
- 게임 진행 시 dangerLevel 누적 → 5 도달 시 어느 씬이든 자동으로 END_CAUGHT 트리거
- 매트릭스 미니게임에서 모든 카드를 정확히 배치하면 `timelineReconstructed = true`, 히든 도덕 엔딩 진입 조건

---

> **범인은 한 명이었다.**
> **그러나 사건은 모두가 만든 것이었다.**
