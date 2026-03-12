# Category Files

`categories/*.yml` 파일은 카테고리 하나와 그 안의 엔트리 목록을 정의합니다.

## 목차
- [전체 예시](#전체-예시)
- [카테고리 기본 정보](#카테고리-기본-정보)
- [rewardButton](#rewardbutton)
- [claimedRewardButton](#claimedrewardbutton)
- [entries](#entries)
- [주의사항](#주의사항)

## 전체 예시

```yml
id: mining
name: "<aqua>광물"
reward:
  - "give <player> diamond 1"
  - "effect give <player> haste 10 0 true"

rewardButton:
  material: CHEST
  custom-model-data:
    floats: [1001]
    flags: []
    strings: []
  name: "<green>광물 카테고리 보상"
  lore:
    - "<gray>광물 카테고리를 모두 완료하면"
    - "<gray>보상을 수령할 수 있습니다."

claimedRewardButton:
  material: MINECART
  custom-model-data:
    floats: [1002]
    flags: []
    strings: []
  name: "<gray>광물 카테고리 보상 수령 완료"
  lore:
    - "<dark_gray>이미 보상을 수령했습니다."

entries:
  - id: coal
    name: "<white>석탄"
    description: "<gray>석탄을 도감에 등록합니다."
    material: COAL
    amount: 16
    reward: "give <player> coal 1"

  - id: diamond
    name: "<aqua>다이아몬드"
    description: "<gray>다이아몬드를 도감에 등록합니다."
    material: DIAMOND
    custom-model-data:
      floats: [2001]
      flags: []
      strings: []
    amount: 1
    reward:
      - "give <player> diamond 1"
      - "effect give <player> luck 10 0 true"
```

## 카테고리 기본 정보

```yml
id: mining
name: "<aqua>광물"
reward: "give <player> diamond 1"
```

- `id`: 카테고리 내부 식별자입니다. 파일명이 아니라 이 값이 실제 카테고리 식별자입니다.
- `name`: GUI에 표시되는 카테고리 이름입니다.
- `reward`: [선택] 카테고리 완료 보상 명령입니다. 문자열 1개 또는 문자열 리스트로 작성할 수 있습니다.
- `reward`에서 지원하는 치환값: `<player>`

예시:

```yml
reward: "give <player> diamond 1"
```

```yml
reward:
  - "give <player> diamond 1"
  - "effect give <player> haste 10 0 true"
```

## rewardButton

`rewardButton`은 카테고리 보상 수령 전 버튼입니다. 필수입니다.

```yml
rewardButton:
  material: CHEST
  custom-model-data:
    floats: [1001]
    flags: []
    strings: []
  name: "<green>광물 카테고리 보상"
  lore:
    - "<gray>광물 카테고리를 모두 완료하면"
    - "<gray>보상을 수령할 수 있습니다."
```

- `material`: Bukkit `Material` 이름입니다.
- `custom-model-data`: [선택] CustomModelData 설정 객체입니다.
  - `floats`: [선택] float 리스트입니다.
  - `flags`: [선택] boolean 리스트입니다.
  - `strings`: [선택] 문자열 리스트입니다.
- `name`: 버튼 이름입니다.
- `lore`: [선택] 버튼 설명 문자열 리스트입니다.

## claimedRewardButton

`claimedRewardButton`은 카테고리 보상 수령 후 버튼입니다. 필수입니다.

```yml
claimedRewardButton:
  material: MINECART
  custom-model-data:
    floats: [1002]
    flags: []
    strings: []
  name: "<gray>광물 카테고리 보상 수령 완료"
  lore:
    - "<dark_gray>이미 보상을 수령했습니다."
```

- `material`: Bukkit `Material` 이름입니다.
- `custom-model-data`: [선택] CustomModelData 설정 객체입니다.
  - `floats`: [선택] float 리스트입니다.
  - `flags`: [선택] boolean 리스트입니다.
  - `strings`: [선택] 문자열 리스트입니다.
- `name`: 수령 완료 후 보여줄 버튼 이름입니다.
- `lore`: [선택] 수령 완료 후 보여줄 버튼 설명입니다.

## entries

```yml
entries:
  - id: coal
    name: "<white>석탄"
    description: "<gray>석탄을 도감에 등록합니다."
    material: COAL
    amount: 16
    reward: "give <player> coal 1"
```

- `id`: 엔트리 ID suffix입니다. 최종 엔트리 ID는 `<category>.<id>` 형태로 생성됩니다.
- `name`: GUI에 표시되는 엔트리 이름입니다.
- `description`: 엔트리 설명입니다.
- `material`: 등록 대상 Bukkit `Material`입니다.
- `custom-model-data`: [선택] 등록 대상 아이템의 CustomModelData 설정 객체입니다. 설정하면 재질과 floats/flags/strings가 모두 일치해야 등록됩니다.
  - `floats`: [선택] float 리스트입니다.
  - `flags`: [선택] boolean 리스트입니다.
  - `strings`: [선택] 문자열 리스트입니다.
- `amount`: 필요한 등록 수량입니다.
- `reward`: [선택] 엔트리 등록 보상 명령입니다. 문자열 1개 또는 문자열 리스트를 사용할 수 있습니다.

보상 예시:

```yml
reward: "give <player> coal 1"
```

```yml
reward:
  - "give <player> diamond 1"
  - "effect give <player> luck 10 0 true"
```

## 주의사항

- 카테고리 파일명은 중요하지 않습니다. 실제 식별자는 파일 안의 `id`입니다.
- `rewardButton`, `claimedRewardButton`은 둘 다 필수입니다.
- `entries.id`는 카테고리 안에서 중복되면 안 됩니다.