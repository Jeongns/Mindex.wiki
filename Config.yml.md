# Config.yml

`config.yml`은 플러그인 전역 설정 파일입니다.

## 목차
- [전체 예시](#전체-예시)
- [player-state-storage](#player-state-storage)
- [database](#database)
- [locked-entry-display](#locked-entry-display)
- [sounds](#sounds)
- [messages](#messages)
- [auto-save-interval-minutes](#auto-save-interval-minutes)

## 전체 예시

```yml
player-state-storage: FILE

database:
  jdbc-url: "jdbc:postgresql://localhost:5432/mindex"
  username: "postgres"
  password: "postgres"

locked-entry-display:
  mode: FIXED_ITEM
  material: BARRIER
  name: "<gray>미등록 엔트리"
  string-prefix: "locked/"
  custom-model-data:
    floats: [1001]
    flags: []
    strings: []

sounds:
  menu-select:
    enabled: true
    sound: minecraft:ui.button.click
    volume: 1.0
    pitch: 1.0
  registration-success:
    enabled: true
    sound: minecraft:entity.player.levelup
    volume: 1.0
    pitch: 1.2
  registration-fail:
    enabled: true
    sound: minecraft:entity.villager.no
    volume: 1.0
    pitch: 1.0

messages:
  registration:
    success: "<green>도감이 등록되었습니다: <white><entry_name>"
    already-registered: "<yellow>이미 등록된 도감입니다."
    requirement-not-met: "<red>등록 조건을 만족하지 못했습니다."
  category-reward:
    success: "<green>카테고리 완료 보상을 수령했습니다."
    not-complete: "<red>아직 이 카테고리를 모두 완성하지 못했습니다."
    already-claimed: "<yellow>이미 이 카테고리 보상을 수령했습니다."

auto-save-interval-minutes: 1
```

## player-state-storage

```yml
player-state-storage: FILE
```

- `FILE`: 플러그인 폴더 아래 yml 파일로 저장합니다.
- `IN_MEMORY`: 메모리에만 저장합니다. 서버 재시작 시 초기화됩니다.
- `POSTGRESQL`: PostgreSQL 데이터베이스에 저장합니다.
- `MYSQL`: MySQL 데이터베이스에 저장합니다.
- 이 값은 `/mindex reload`가 아니라 서버 재시작 후 반영됩니다.

## database

`POSTGRESQL` 또는 `MYSQL` 선택 시 사용하는 공통 DB 설정입니다.

```yml
database:
  jdbc-url: "jdbc:postgresql://localhost:5432/mindex"
  username: "postgres"
  password: "postgres"
```

- `jdbc-url`: JDBC 접속 URL입니다.
  - PostgreSQL 예시: `jdbc:postgresql://localhost:5432/mindex`
  - MySQL 예시: `jdbc:mysql://localhost:3306/mindex`
- `username`: DB 접속 계정입니다.
- `password`: DB 접속 비밀번호입니다. 없으면 빈 문자열도 가능합니다.
- `database.*` 설정도 `/mindex reload`가 아니라 서버 재시작 후 반영됩니다.

## locked-entry-display

미등록 엔트리를 어떤 아이템으로 보여줄지 정합니다.

```yml
locked-entry-display:
  mode: FIXED_ITEM
  material: BARRIER
  name: "<gray>미등록 엔트리"
  string-prefix: "locked/"
  custom-model-data:
    floats: [1001]
    flags: []
    strings: []
```

- `mode`: 잠금 엔트리 표시 방식입니다.
  - `FIXED_ITEM`: 모든 잠금 엔트리를 같은 아이템으로 표시합니다.
  - `ENTRY_ITEM_CUSTOM_MODEL_DATA`: 엔트리 원래 재질을 유지하고 CustomModelData만 바꿉니다.
  - `FIXED_ITEM_ENTRY_MATERIAL_STRING`: 지정한 아이템을 사용하고 `string-prefix + entry material` 값을 `custom-model-data.strings`에 동적으로 적용합니다.
- `material`: `FIXED_ITEM`, `FIXED_ITEM_ENTRY_MATERIAL_STRING` 모드에서 사용할 Bukkit `Material`입니다.
- `name`: [선택] 잠금 엔트리 이름입니다. 비워두면 원래 엔트리 이름을 그대로 사용합니다.
- `string-prefix`: [선택] `FIXED_ITEM_ENTRY_MATERIAL_STRING` 모드에서 사용할 문자열 접두사입니다. 예: `locked/` + `diamond` -> `locked/diamond`
- `custom-model-data`: [선택] CustomModelData 설정 객체입니다.
  - `floats`: [선택] float 리스트입니다.
  - `flags`: [선택] boolean 리스트입니다.
  - `strings`: [선택] 문자열 리스트입니다.

## sounds

GUI에서 재생할 사운드 설정입니다.

```yml
sounds:
  menu-select:
    enabled: true
    sound: minecraft:ui.button.click
    volume: 1.0
    pitch: 1.0
```

각 사운드 항목은 같은 구조를 사용합니다.

- `enabled`: `true`면 재생, `false`면 비활성화입니다.
- `sound`: 마인크래프트 사운드 키입니다.
- `volume`: 소리 크기입니다.
- `pitch`: 음높이입니다.

지원 항목:
- `menu-select`: 페이지 이동, 카테고리 선택 같은 일반 클릭 사운드
- `registration-success`: 도감 등록 성공 사운드
- `registration-fail`: 도감 등록 실패 또는 수령 실패 사운드

## messages

GUI 메시지 템플릿입니다. MiniMessage 문법을 사용합니다.

```yml
messages:
  registration:
    success: "<green>도감이 등록되었습니다: <white><entry_name>"
    already-registered: "<yellow>이미 등록된 도감입니다."
    requirement-not-met: "<red>등록 조건을 만족하지 못했습니다."
```

### registration

- `success`: 등록 성공 메시지입니다. `<entry_name>`을 사용할 수 있습니다.
- `already-registered`: 이미 등록한 엔트리를 다시 등록하려 할 때 메시지입니다.
- `requirement-not-met`: 필요한 아이템 또는 수량이 부족할 때 메시지입니다.

### category-reward

- `success`: 카테고리 보상 수령 성공 메시지입니다.
- `not-complete`: 카테고리를 아직 다 채우지 못했을 때 메시지입니다.
- `already-claimed`: 이미 해당 카테고리 보상을 받은 경우 메시지입니다.

## auto-save-interval-minutes

```yml
auto-save-interval-minutes: 1
```

- dirty 상태 플레이어 데이터를 몇 분마다 저장할지 정합니다.
- `0`: 자동 저장 비활성화
- `1` 이상: 해당 분 간격으로 자동 저장
