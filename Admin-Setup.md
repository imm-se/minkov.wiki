# 관리자 초기 설정

아래 위치 등록은 게임 안에서 **OP 권한**으로 실행합니다. `<맵>`은 실제 이름으로 바꾸며, 예제에서는 `tvs`를 사용합니다.

## 1. 로비와 맵

로비 중심에 서서 실행합니다.

```mcfunction
/raid admin lobby
/raid map create tvs
/raid map select tvs
```

플레이어가 출격할 위치마다 이동하여 반복합니다. 동시 참가자 수에 맞춰 충분한 **서로 다른 스폰 위치**를 준비합니다.

```mcfunction
/raid admin spawn tvs
```

탈출구마다 이동해 등록합니다.

```mcfunction
/raid admin extract tvs
/raid map enable tvs
/raid map info tvs
```

등록 위치는 차원·좌표를 기준으로 저장합니다. `/raid map select <맵>`으로 관리자 편집 맵을 선택하면 맵 인수를 생략하는 명령에서 그 맵을 사용합니다. 맵별 스폰·탈출구·보급·몹·보스 지점은 각각 독립적입니다.

## 2. 인원과 시험 시작

```mcfunction
/raid admin queue 2 16 30
```

최소 2명·최대 16명·카운트다운 30초의 예입니다. **모든 맵에 공통 적용**되며 최소·최대 인원은 1~64, 대기 시간은 5~300초입니다. 레이드 본 경기의 30분 제한시간을 변경하는 명령은 아닙니다.

```mcfunction
/raid join tvs
/raid admin start tvs
/raid admin stop
```

강제 시작도 유효한 맵·스폰·참가자가 필요합니다. 먼저 대기열에 참가해 테스트합니다. 진행 중인 맵은 위치 편집을 제한합니다.

## 3. 보급·가격·NPC

상자 블록을 설치하고 바라본 채 등록합니다. 공중의 아무 좌표에 등록하는 명령이 아닙니다.

```mcfunction
/setsupply common tvs
/raid admin loot common
```

등급 ID는 `common`, `uncommon`, `advanced`, `rare`입니다. 위치 등록과 안에 나올 확률표 등록은 별개입니다. [보급품과 금고](Economy-and-Supplies)

가격을 등록할 아이템을 주 손에 들고 실행합니다.

```mcfunction
/raid admin price 10000 5000
```

앞은 구매 기준가, 뒤는 고정 매입가입니다. 구매 기준가 0은 고정가 구매 목록에 내놓지 않는 용도로 사용하며, 양수 매입가의 창고 판매·보급 보장 추첨 기준은 별도로 유지합니다. 접선책의 수동 상품 가격과 플레이어 매물 가격은 각각 따로 설정합니다.

로비에 접선책을 배치하고 필요하면 상품·교환·임무를 등록합니다. NPC에는 `server.properties`의 **`spawn-npcs=true`**가 필요합니다. [접선책 설정](Contacts-and-Missions)

## 4. 몹·보스

OP 크리에이티브에서 맵 전용 설정 툴을 받습니다.

```mcfunction
/raid admin spawntool tvs
```

주 손에 들고 바닥 우클릭 → 일반 몹/보스 → 설정 → 저장. 이름은 자동 생성합니다. 기존 표시 기둥을 우클릭하면 편집·삭제합니다. 마지막 저장 설정은 다음 설치에도 유지합니다. [소환 툴 상세](Mobs-and-Bosses)

## 5. 튜토리얼

각 위치로 이동해 따로 실행합니다.

```mcfunction
/raid tutorial spawn
/raid tutorial finish 2
/raid tutorial enable
```

`finish 2`는 완료 감지 반경 2블록입니다. 로비·시작·완료 위치를 유효하게 설정한 뒤 활성화합니다. 첫 접속자에게 적용하며, 기존 플레이어를 다시 보내려면 `/raid tutorial reset <플레이어>`를 사용합니다. `/raid tutorial skip <플레이어>`는 완료 처리 후 로비로 보냅니다. 비활성화는 `/raid tutorial disable`입니다.

## 6. 사격장과 표적

사격장 입장 지점에서 실행합니다.

```mcfunction
/raid admin range
/raid target add
```

표적은 원하는 위치마다 등록합니다. 바라본 표적은 `/raid target edit`, `/raid target reset`, `/raid target remove`로 관리합니다. 플레이어는 사격장 B키 메뉴에서 방어구를 선택할 수 있습니다.

## 7. 운영 도구

| 명령 | 동작 |
|---|---|
| `/raid admin junk` | 등록된 잡동사니를 이름·NBT 그대로 꺼내는 목록. OP 크리에이티브 전용 |
| `/raid admin giveitem <플레이어>` | 손의 아이템을 대상 창고에 복사 지급 |
| `/raid admin givecoins <플레이어> <금액>` | 대상에게 코인 추가 지급 |
| `/raid admin stash <플레이어>` | 대상 개인 창고 열기. 아이템을 꺼낼 수도 있음 |
| `/raid admin market add <수량> <개당가격>` | 손 아이템을 소비하지 않고 거래소 등록. OP 매물 등록 수 제한 없음 |
| `/raid admin market deleteheld` | 손 아이템과 일치하는 모든 판매자의 매물 영구 삭제. 반환·환불 없음 |

거래소 삭제는 이름·총기 ID 등의 상품 정체성을 구분하고, 방어구는 내구 상태별 일치 매물을 함께 처리합니다. 먼저 주 손 아이템을 확인하고 실행합니다. 총기는 본체만 등록하며 부착물은 별도 등록합니다.

현재 맵을 없애려면 `/raid map delete <맵>`을 사용합니다. 이는 설정을 삭제하며 건축물을 철거하지 않습니다. `default`도 다른 맵과 마찬가지로 관리하되 활성 레이드·대기 상태를 먼저 정리합니다.
