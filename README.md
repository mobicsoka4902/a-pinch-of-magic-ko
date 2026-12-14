# A Pinch of Magic 비공식 한국어 패치 v1.0.0

개인이 만든 무료·비영리 팬 한국어 패치입니다.
원작자 Crystal Game Works와 공식 배포처가 제작하거나 승인한 공식 제품이 아닙니다.
게임 및 원작 관련 권리는 해당 권리자에게 있습니다.

> 게임 본편이 필요합니다. Steam에서 무료로 받을 수 있습니다.

## 원작 게임

Crystal Game Works가 NaNoRenO 게임 잼을 위해 한 달 동안 만든 짧은 비주얼 노벨입니다.
마녀인 주인공이 바닷가 마을 린스데일에서 할머니가 내팽개친 카페를 되살리는 이야기로, 키아나 루트와 미하일 루트가 있습니다.

## 번역 범위

- 본편 대사 전체 2,590줄 (공통 루트, 키아나 루트, 미하일 루트)
- 선택지 32개, 이름 입력창, 메뉴·설정·확인창 문구, 크레딧, 화자 이름표
- 한글 글꼴: 고운돋움, 고운바탕 Bold (SIL Open Font License)
  - `tl/korean/gui/Nunito-Regular.ttf`는 **고운돋움**, `tl/korean/gui/gabriola Font Download.ttf`는 **고운바탕 Bold**입니다(원래 게임 글꼴 자리를 대신하도록 파일 이름만 바꿈).

번역하지 않은 것: 타이틀 로고 그림(게임 제목)

주인공의 대명사(He/She/They) 선택은 그대로 되지만, 한국어에서는 대명사가 거의 드러나지 않아 어느 쪽을 골라도 같은 문장으로 나옵니다.

## 번역 방식

이 패치의 번역은 AI(Claude)로 만든 뒤 사람이 확인하며 고쳤습니다.
어색하거나 틀린 문장이 있으면 Issues로 알려 주세요.

## 지원 환경

- Steam판 (Windows, 게임 버전 1.2)
- 다른 판매처 판본과 Mac·Linux판은 확인하지 않았습니다.

## 설치

1. [`release/APinchOfMagic_한글패치.zip`](release/APinchOfMagic_한글패치.zip)를 받습니다.
2. 압축 안의 `A Pinch of Magic` 폴더를 Steam 게임 폴더의 **상위 폴더**(`steamapps\common`)에 그대로 덮어씁니다.
   - 게임 폴더: Steam 라이브러리에서 게임 우클릭 → 관리 → 로컬 파일 보기
   - 보통 `C:\Program Files (x86)\Steam\steamapps\common\A Pinch of Magic`
   - 원래 게임 파일은 하나도 덮어쓰지 않고 새 파일만 추가됩니다.
3. 게임을 켜면 한국어로 나옵니다.

### 삭제

`game\korean_patch.rpy`와 `game\tl\korean` 폴더를 지우면 원래대로 돌아갑니다.

## 들어 있는 것

| 경로 | 내용 |
|---|---|
| `game/korean_patch.rpy` | 시작할 때 한국어로 맞추는 설정 |
| `game/tl/korean/` | 번역 대사(`script.rpy`, `kianaroute.rpy`, `MikhailRoute.rpy`), 화면 문구(`common.rpy`), 글꼴 |

저장소 구성: `release/`에 설치용 압축, `patch/`에 같은 내용을 풀어 둔 파일이 있습니다.

## 변경 기록

- v1.0.0 — 첫 공개판
