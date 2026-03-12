# Gui.yml

`gui.yml`은 도감 GUI의 심볼, 레이아웃, 타이틀을 정의하는 파일입니다.

## 목차
- [전체 예시](#전체-예시)
- [defaultSymbols](#defaultsymbols)
- [categorySymbols](#categorysymbols)
- [view 공통 작성법](#view-공통-작성법)
- [entryView](#entryview)
- [defaultView](#defaultview)
- [주의사항](#주의사항)

## 전체 예시

```yml
defaultSymbols:
  "#":
    role: BORDER
    material: GRAY_STAINED_GLASS_PANE
    name: " "

  "<":
    role: PREV_PAGE
    material: ARROW
    name: "<yellow>이전 페이지"

  ">":
    role: NEXT_PAGE
    material: ARROW
    name: "<yellow>다음 페이지"

  "D":
    role: OPEN_DEFAULT
    material: COMPASS
    name: "<yellow>카테고리 선택으로"

  "E":
    role: ENTRY_SLOT
    material: PAPER
    name: "<gray>도감 엔트리"

  "R":
    role: CLAIM_CATEGORY_REWARD

categorySymbols:
  "M":
    categoryId: mining
    material: DIAMOND_PICKAXE
    name: "<aqua>광물 도감"
    lore:
      - "<gray>광물 카테고리 보기"

  "F":
    categoryId: fishing
    material: FISHING_ROD
    name: "<dark_aqua>낚시 도감"
    lore:
      - "<gray>낚시 카테고리 보기"

entryView:
  title: "<gold>도감 - <white><category_name> <gray>(<page>/<max_page>)"
  rows: 6
  layout:
    - "#########"
    - "#EEEEEEE#"
    - "#EEEEEEE#"
    - "#EEEEEEE#"
    - "#EEEEEEE#"
    - "#<#D#R#>#"

defaultView:
  title: "<gold>도감 카테고리"
  rows: 6
  layout:
    - "#########"
    - "#M.....F#"
    - "#.......#"
    - "#.......#"
    - "#.......#"
    - "#########"
```

## defaultSymbols

`defaultSymbols`는 공통 심볼 정의입니다. 테두리, 페이지 이동, 기본 화면 복귀, 엔트리 슬롯, 카테고리 보상 버튼 같은 공용 요소를 여기서 정의합니다.

```yml
defaultSymbols:
  "#":
    role: BORDER
    material: GRAY_STAINED_GLASS_PANE
    name: " "
```

- `"<symbol>"`: 레이아웃에서 사용할 한 글자 심볼입니다.
- `role`: 심볼 역할입니다.
- `material`: [선택] Bukkit `Material` 이름입니다.
- `name`: [선택] 버튼 표시 이름입니다.
- `lore`: [선택] 버튼 설명 문자열 리스트입니다.

### role

- `BORDER`: 장식용 심볼입니다. 클릭 동작이 없습니다.
- `ENTRY_SLOT`: 도감 엔트리가 실제로 배치되는 슬롯입니다.
- `PREV_PAGE`: 이전 페이지 이동 버튼입니다.
- `NEXT_PAGE`: 다음 페이지 이동 버튼입니다.
- `OPEN_DEFAULT`: 기본 카테고리 선택 화면으로 돌아가는 버튼입니다.
- `CLAIM_CATEGORY_REWARD`: 현재 카테고리 완료 보상 수령 버튼입니다.
- `ENTRY_SLOT`은 `role`만 정의해도 됩니다.
- `CLAIM_CATEGORY_REWARD`도 `role`만 정의해도 됩니다. 실제 아이콘과 이름은 `categories/*.yml`의 `rewardButton`, `claimedRewardButton`을 사용합니다.

## categorySymbols

`categorySymbols`는 기본 화면에서 특정 카테고리를 여는 버튼 정의입니다. 이 섹션은 `role`을 적지 않습니다. 현재 코드는 모든 `categorySymbols`를 자동으로 `CATEGORY_BUTTON`으로 처리합니다.

```yml
categorySymbols:
  "M":
    categoryId: mining
    material: DIAMOND_PICKAXE
    name: "<aqua>광물 도감"
    lore:
      - "<gray>광물 카테고리 보기"
```

- `"<symbol>"`: 레이아웃에서 사용할 한 글자 심볼입니다.
- `categoryId`: 클릭 시 열 카테고리 ID입니다. 실제 `categories/*.yml` 안의 `id`와 같아야 합니다.
- `material`: 버튼 아이템 재질입니다.
- `name`: [선택] 버튼 표시 이름입니다.
- `lore`: [선택] 버튼 설명입니다.

## view 공통 작성법

`entryView`와 `defaultView`는 같은 구조를 사용합니다.

```yml
entryView:
  title: "<gold>도감 - <white><category_name> <gray>(<page>/<max_page>)"
  rows: 6
  layout:
    - "#########"
    - "#EEEEEEE#"
    - "#EEEEEEE#"
    - "#EEEEEEE#"
    - "#EEEEEEE#"
    - "#<#D#R#>#"
```

- `title`: GUI 제목입니다.
- `rows`: 인벤토리 행 수입니다. `1~6`만 가능합니다.
- `layout`: 문자열 리스트입니다. 각 줄은 정확히 9글자여야 합니다.

### layout 작성법

`layout`은 심볼을 조합해서 GUI 모양을 그리는 영역입니다.

```yml
layout:
  - "#########"
  - "#M.....F#"
  - "#.......#"
  - "#.......#"
  - "#.......#"
  - "#########"
```

- 한 줄은 인벤토리 한 행입니다.
- 각 줄은 정확히 `9글자`여야 합니다.
- `rows` 값과 `layout` 줄 수는 같아야 합니다.
- `#`, `M`, `F`, `E`, `<`, `>` 같은 문자 하나하나가 심볼입니다.
- 각 심볼은 `defaultSymbols` 또는 `categorySymbols`에 정의되어 있어야 합니다.
- `.` 은 빈 공간입니다. 아무 아이템도 배치하지 않습니다.

예시 해석:

```yml
- "#M.....F#"
```

- `#`: 테두리
- `M`: 광물 카테고리 버튼
- `.....`: 빈 공간
- `F`: 낚시 카테고리 버튼
- 마지막 `#`: 테두리

## entryView

`entryView`는 카테고리 상세 화면입니다.

```yml
entryView:
  title: "<gold>도감 - <white><category_name> <gray>(<page>/<max_page>)"
  rows: 6
  layout:
    - "#########"
    - "#EEEEEEE#"
    - "#EEEEEEE#"
    - "#EEEEEEE#"
    - "#EEEEEEE#"
    - "#<#D#R#>#"
```

- `<category_name>`, `<page>`, `<max_page>`를 제목에서 사용할 수 있습니다.
- 보통 `ENTRY_SLOT`, `PREV_PAGE`, `NEXT_PAGE`, `OPEN_DEFAULT`, `CLAIM_CATEGORY_REWARD`를 함께 배치합니다.

## defaultView

`defaultView`는 카테고리 선택 화면입니다.

```yml
defaultView:
  title: "<gold>도감 카테고리"
  rows: 6
  layout:
    - "#########"
    - "#M.....F#"
    - "#.......#"
    - "#.......#"
    - "#.......#"
    - "#########"
```

- 보통 `categorySymbols`에 정의한 심볼을 배치합니다.
- `CLAIM_CATEGORY_REWARD`는 `defaultView`에 둘 수 없습니다.

## 주의사항

- `layout`에 사용한 심볼은 반드시 `defaultSymbols` 또는 `categorySymbols`에 정의돼 있어야 합니다.
- `rows`와 `layout` 줄 수가 맞아야 합니다.
- `ENTRY_SLOT`은 `entryView`에서만 사용하는 것이 자연스럽습니다.
- `CLAIM_CATEGORY_REWARD`는 카테고리 상세 화면에 두는 것을 권장합니다.
- `categoryId`는 실제 존재하는 카테고리 ID여야 합니다.
