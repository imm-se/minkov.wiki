# 접선책과 임무

접선책은 로비에 배치한 **주민 모양 NPC**입니다. 우클릭해 구매·교환·임무를 이용합니다. 고정가 판매는 창고에서도 할 수 있고, 플레이어 거래소는 별도로 유지합니다.

## 기본 접선책

| ID | 이름 | 기본 해금 레벨 | 기본 취급 |
|---|---|---:|---|
| `joel` | 조엘 개리슨 | 0 | 총기·탄약·부착물 |
| `evita` | 에비타 | 0 | 의료품·식량 |
| `deke` | 디케 빈슨 | 3 | 방어구·잡동사니, 한정 교환·판매 |
| `thomas` | 토마스 에드워드 | 9 | 총기·탄약·일부 부착물 |
| `randall` | 랜달 피셔 | 12 | 총기·탄약·방어구 |

표는 새로 생성되는 기본 설정입니다. 이미 존재하는 `contacts.json`의 값이 우선하며 파일 교체 없이 기본값을 강제로 덮어쓰지 않습니다.

**한정 판매·수동 갱신·자동 교환 회전은 디케(`deke`)만** 사용합니다. 다른 접선책에게 과거에 `limited: true`로 등록한 상품은 일반 상품으로 취급합니다. NPC 화면에서 보이는 가격·수량·해금 조건이 실제 거래 기준입니다.

## 플레이어 거래

1. NPC를 우클릭하고 구매/교환 목록을 선택합니다.
2. 상품과 수량을 고릅니다.
3. 필요한 코인과 창고의 재료, 지급 수량을 확인합니다.
4. 최종 확인을 누릅니다. 결과는 **개인 창고**로 들어갑니다.

교환 재료는 창고에서 가져옵니다. 인벤토리에만 들고 있다면 먼저 창고에 보관합니다. 새로고침 중 상품이나 재고가 바뀌면 다시 확인해야 합니다. 임무 신뢰도와 해금 조건에 따라 이용 가능한 상품·할인이 달라질 수 있습니다.

## NPC 배치

`server.properties`에서 **`spawn-npcs=true`**로 설정하고 서버를 재시작합니다. `false`이면 이 모드가 만든 주민도 서버가 제거하여 생겼다 사라지는 깜빡임이 발생할 수 있습니다.

NPC를 놓을 위치에 서서 원하는 방향을 바라보고 실행합니다.

```mcfunction
/raid contact list
/raid contact npc joel
/raid contact npc evita
/raid contact npc deke
/raid contact npc thomas
/raid contact npc randall
```

각 명령은 **해당 위치에서 따로** 실행합니다. NPC는 배치 당시 바라보는 방향을 사용합니다. `/raid contact remove <ID>`는 배치 NPC를 제거하며 거래·신뢰도 기록은 유지합니다.

## 수동 구매 상품과 교환 등록

지급할 결과 아이템을 원하는 개수로 주 손에 들고 실행합니다.

```mcfunction
/raid contact offer add joel starter_ammo 10000
```

`starter_ammo`는 관리자가 정하는 고유 상품 ID입니다. `10000`은 **한 묶음 가격**이며 필수입니다. 손에 든 개수가 지급 수량이 되고 아이템은 소비하지 않습니다. NBT·커스텀 이름도 템플릿에 저장합니다.

교환으로 바꾸려면 **재료 아이템**을 주 손에 들고 실행합니다.

```mcfunction
/raid contact offer ingredient joel starter_ammo 3
```

해당 상품에 현재 손의 품목 3개를 재료로 추가하며 **코인 가격은 0으로 바뀝니다.** 여러 재료를 추가할 수 있습니다. 코인도 함께 받으려면 JSON의 상품 가격을 직접 설정합니다. 삭제:

```mcfunction
/raid contact offer remove joel starter_ammo
```

자동 생성 상품은 이 수동 상품 삭제 명령 대신 JSON의 `autoCatalog`, `categories` 등으로 관리합니다.

## 설정 파일과 관리 명령

설정 파일은 **`config/extractionraid/contacts.json`**입니다. 수정 후 다음을 실행합니다.

```mcfunction
/raid contact reload
```

| 명령 | 동작 |
|---|---|
| `/raid contact restock deke` | 디케 목록·재고를 관리자 권한으로 갱신 |
| `/raid contact rep <플레이어> <ID> <값>` | 해당 플레이어의 접선책 신뢰도 설정 |

주요 설정은 `unlockLevel`, `canSell`, `autoCatalog`, `categories`, `autoBarters`, `resetSeconds`, `resetOffsetSeconds`, `dailyRefreshes`, `rotationSize`, `loyalty`, `offers`입니다. `loyalty`에는 신뢰도와 할인 단계를 정의합니다. 디케 이외 접선책은 회전 기능을 켜는 설정을 넣어도 한정 판매자가 되지 않습니다.

## 접선책 임무

NPC의 임무 메뉴에서 수락 → 목표 진행 → 돌아와 보상 수령 순서로 이용합니다. 물품 제출은 **창고에서 부분 제출**할 수 있으며 최종 확인을 거칩니다. 이미 제출한 재료는 임무를 포기해도 돌아오지 않습니다.

임무는 `contacts.json`의 `missions`에 정의합니다. 각 임무에는 고유 `id`, 접선책 `contact`, `title`, `description`, `repeat`, `objectives`를 지정합니다. 필요하면 `prerequisites`·`minLevel`·`minReputation`·보상 `coins`·`xp`·`reputation`·`rewards`를 설정합니다. 정확한 필드 이름과 조건은 생성된 파일 형식을 따라 편집합니다.

| 목표 타입 | 의미 |
|---|---|
| `DELIVER` | 창고 아이템 제출 |
| `EXTRACT` | 탈출 성공 |
| `PLAYER_KILL` | 레이드 플레이어 처치 |
| `MOB_KILL` | 레이드 몹 처치 |
| `VISIT` | 지정 구역 방문 |
| `LOOT_EXTRACT` | 레이드에서 얻은 지정 전리품을 갖고 탈출 |

반복 방식은 `once`·`daily`·`weekly`입니다. 목표의 맵·엔티티·위치·반경·`surviveRaid` 조건을 설정할 수 있습니다. 동시에 받을 수 있는 임무는 기본 8개입니다. 모드가 넣는 예제 임무는 운영자가 원하는 내용으로 바꿀 수 있습니다.

이 접선책 임무는 모드에 내장된 기능입니다. **FTB Quests는 별도 선택 연동**이며 설치하지 않아도 접선책 임무를 이용할 수 있습니다. [레벨과 FTB 연동](Progression-and-Quests)
