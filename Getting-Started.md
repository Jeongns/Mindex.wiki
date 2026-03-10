# Getting Started

## 1. 서버에 플러그인 넣기

`plugins` 폴더에 Mindex jar를 넣고 서버를 실행합니다.

## 2. 생성되는 기본 파일

첫 실행 후 기본적으로 아래 파일들을 사용하게 됩니다.

```text
plugins/Mindex/
├─ config.yml
├─ gui.yml
└─ categories/
   ├─ mining.yml
   └─ fishing.yml
```

## 3. 가장 먼저 수정할 파일

- `config.yml`: 저장소 타입, 메시지, 사운드, 잠금 엔트리 표시 방식
- `gui.yml`: 카테고리 선택 화면, 상세 화면 레이아웃
- `categories/*.yml`: 실제 도감 데이터, 엔트리, 보상

## 4. 테스트 흐름

1. `categories/*.yml`에서 엔트리와 보상을 작성합니다.
2. `gui.yml`에서 카테고리 버튼과 엔트리 슬롯 레이아웃을 맞춥니다.
3. `/mindex reload`로 설정을 다시 읽습니다.
4. `/mindex view`로 실제 화면을 확인합니다.

## 5. 저장소 선택

`config.yml`의 `player-state-storage`로 저장소를 선택합니다.

- `FILE`: 테스트와 소규모 서버에 무난함
- `IN_MEMORY`: 개발용, 재시작 시 데이터 초기화
- `POSTGRESQL`, `MYSQL`: DB 사용 서버용

DB 설정을 바꿨다면 `/mindex reload`가 아니라 서버를 재시작해야 합니다.
