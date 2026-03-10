# Mindex Wiki

Mindex는 `config.yml`, `gui.yml`, `categories/*.yml`을 수정해서 도감 동작을 커스터마이즈하는 플러그인입니다.

## 문서 시작

- [[Getting-Started]]: 설치 후 가장 먼저 확인할 내용
- [[Config.yml]]: 전역 설정 파일 설명
- [[Gui.yml]]: GUI 배치와 버튼 심볼 설정
- [[Category-Files]]: 카테고리별 도감 데이터 작성법

## 커스텀 순서 추천

1. `config.yml`에서 저장소, 메시지, 사운드, 잠금 아이템 표시를 정합니다.
2. `gui.yml`에서 카테고리 선택 화면과 도감 상세 화면 레이아웃을 만듭니다.
3. `categories/*.yml`에서 카테고리, 엔트리, 보상 버튼, 보상 명령을 작성합니다.
4. `/mindex reload`로 설정을 다시 읽습니다.

## 주의

- `player-state-storage`, `database.*` 변경은 `/mindex reload`가 아니라 서버 재시작 후 반영됩니다.
- `gui.yml`은 reload 되지만, 이미 열려 있는 GUI는 다시 열어야 새 설정이 보입니다.
- `categories/*.yml`에서 실제 식별자는 파일명이 아니라 내부 `id`입니다.
