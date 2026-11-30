# 명령어

Extraction Raid **1.3.2**, TaCZ 방어구 **1.0.2** 기준입니다. `<맵>`, `<플레이어>`, `<ID>` 등은 실제 값으로 바꾸는 자리입니다. 대괄호 `[맵]`은 선택 인수이며 입력할 때 괄호를 쓰지 않습니다. 대부분의 위치·손 아이템 명령은 **게임 안의 플레이어**로 실행해야 합니다. OP 표기는 권한 레벨 2 이상을 뜻합니다.

## 플레이어

| 명령 | 기능 |
|---|---|
| `/raidmenu` | 로비 메뉴 |
| `/stash` | 개인 창고·장비 편집. 사격장에서는 사격장 메뉴 |
| `/raid ready` | 장비 편집을 마치고 저장 |
| `/raid join` | 맵 선택 메뉴 |
| `/raid join <맵>` | 지정 맵 출격 대기 |
| `/raid leave` | 출격 대기 취소 |
| `/raid status` | 현재 레이드·대기·잔액 |
| `/raid map` | 맵 선택 메뉴 |
| `/raid map list` | 등록 맵 목록 |
| `/raid map info <맵>` | 맵별 등록 상태 |
| `/market` | 플레이어 거래소 |
| `/market sell <창고칸> <개당가격>` | 창고 1번부터 세는 슬롯의 아이템을 등록. 대량 등록은 GUI 이용 |
| `/raid repair` | 방어구 수리 |
| `/raidlevels` | 레벨별 보상 |
| `/raidquests` | 선택 설치한 FTB Quests 열기 |
| `/raid range` | 사격장 입장 |
| `/raid lobby` | 사격장에서는 복귀, 그 밖에는 로비 메뉴 |
| `/raid target edit` | 바라본 표적 설정. 사격장 이용자·관리자 조건 적용 |
| `/raid target reset` | 바라본 표적 초기화. 이용 상태 확인 |
| `/raid tutorial info` | 튜토리얼 상태 |
| `/raid tutorial restart` | 진행 중인 튜토리얼 시작점으로 이동 |

**`/shop`은 현재 버전에서 제거되었습니다.** NPC 우클릭 구매·교환, 창고 판매, `/market`을 이용합니다. COD Matchmaking의 `/tdm`은 이 모드 명령이 아닙니다.

## OP: 로비·맵·경기

| 명령 | 기능 |
|---|---|
| `/raid admin lobby` | 현재 위치를 로비 중심으로 설정 |
| `/raid map create <맵>` | 맵 설정 생성 |
| `/raid map select <맵>` | 관리자 편집 맵 선택 |
| `/raid map enable <맵>` | 맵 활성화 |
| `/raid map disable <맵>` | 맵 비활성화 |
| `/raid map delete <맵>` | 맵 설정 삭제 |
| `/raid admin spawn [맵]` | 현재 위치에 플레이어 스폰 추가 |
| `/raid admin extract [맵]` | 현재 위치에 탈출구 추가 |
| `/raid admin queue <최소> <최대> <대기초>` | 전 맵 공통 인원·시작 카운트다운 |
| `/raid admin start [맵]` | 해당 맵 대기 참가자로 강제 시작 |
| `/raid admin stop` | 진행 레이드 종료 |
| `/raid admin range` | 현재 위치를 사격장 입장점으로 설정 |
| `/raid admin range info` | 사격장 위치 확인 |
| `/raid admin range clear` | 사격장 위치 설정 해제 |
| `/raid target add` | 표적 배치 |
| `/raid target remove` | 바라본 표적 제거 |

## OP: 보급·가격·아이템·거래소

| 명령 | 기능 |
|---|---|
| `/setsupply <등급> [맵]` | 바라본 상자를 보급 상자로 등록 |
| `/raid admin supplies` | 보급 설정 GUI |
| `/raid admin loot <등급>` | 등급별 확률표 GUI |
| `/raid admin loot <등급> <확률>` | 손 아이템을 0~1 확률로 등록·갱신 |
| `/raid admin clearloot <등급>` | 해당 등급 확률표 제거 |
| `/raid admin refill [맵]` | 유효 등록 상자를 수동 보충 |
| `/raid admin safe instant [맵]` | 바라본 레어 상자를 즉시 개방으로 지정 |
| `/raid admin safe timed [맵]` | 바라본 레어 상자를 30초 금고로 지정 |
| `/raid admin safe at <x> <y> <z> <true/false> [맵]` | 좌표 지정. true는 즉시 개방 |
| `/raid admin safe list [맵]` | 레어 상자 개방 방식 확인 |
| `/raid admin price <구매기준가> <매입가>` | 손 아이템의 고정가 가격표 등록 |
| `/raid admin givecoins <플레이어> <금액>` | 코인 추가 지급 |
| `/raid admin giveitem <플레이어>` | 손 아이템을 대상 창고에 복사 |
| `/raid admin stash <플레이어>` | 다른 플레이어 창고 열기·아이템 꺼내기 |
| `/raid admin market add <수량> <개당가격>` | 손 템플릿을 소비하지 않고 관리자 매물 생성 |
| `/raid admin market deleteheld` | 손 품목과 일치하는 전 판매자 매물 영구 삭제. 반환 없음 |
| `/raid admin junk` | 잡동사니 꺼내기 GUI. OP 크리에이티브 필요 |

## OP: 접선책

| 명령 | 기능 |
|---|---|
| `/raid contact list` | ID·해금·NPC 등록 상태 |
| `/raid contact npc <ID>` | 현재 위치·바라보는 방향으로 NPC 배치 |
| `/raid contact remove <ID>` | NPC만 제거 |
| `/raid contact reload` | `contacts.json` 다시 읽기 |
| `/raid contact restock <ID>` | 관리자 재고 갱신. 한정 판매는 deke만 적용 |
| `/raid contact rep <플레이어> <ID> <값>` | 신뢰도 설정 |
| `/raid contact offer add <ID> <상품ID> <묶음가격>` | 손에 든 결과 아이템·개수로 상품 등록 |
| `/raid contact offer ingredient <ID> <상품ID> <개수>` | 손 품목을 교환 재료로 추가. 코인 가격을 0으로 변경 |
| `/raid contact offer remove <ID> <상품ID>` | 직접 만든 상품 삭제 |

기본 ID는 `joel`, `evita`, `deke`, `thomas`, `randall`입니다. [등록 예시](Contacts-and-Missions)

## OP: 몹·보스 툴

| 명령 | 기능 |
|---|---|
| `/raid admin spawntool [맵]` | 맵 전용 소환 툴. OP 크리에이티브 필요 |
| `/raid admin mobs tool [맵]` | 같은 툴의 별칭 |
| `/raid admin bosses tool [맵]` | 같은 툴의 별칭 |
| `/raid admin mobs list [맵]` | 일반 몹 지점 목록 |
| `/raid admin bosses list [맵]` | 보스 지점 목록 |
| `/raid admin mobs range <지점ID> <블록> [맵]` | 일반 몹 인식 범위 0~128 |
| `/raid admin bosses range <지점ID> <블록> [맵]` | 보스 인식 범위 0~128 |
| `/raid admin bosses chance <지점ID> <확률> [맵]` | 보스 등장 확률 0~1 |
| `/raid admin bosses nbt <지점ID> [맵]` | 보스 NBT 확인 |
| `/raid admin bosses nbt <지점ID> <NBT> [맵]` | 보스 NBT 설정 |
| `/raid admin bosses nbtclear <지점ID> [맵]` | 보스 커스텀 NBT 제거 |

새 설치·편집·삭제는 [소환 툴 GUI](Mobs-and-Bosses)를 권장합니다. 이전 이름 기반 설치 명령은 호환용으로 남아 있지만 새 툴에서는 이름을 입력하지 않습니다.

## OP: 튜토리얼

| 명령 | 기능 |
|---|---|
| `/raid tutorial spawn` | 현재 위치를 시작점으로 설정 |
| `/raid tutorial finish [반경]` | 현재 위치를 완료점으로 설정. 기본 2, 범위 0.5~16 |
| `/raid tutorial enable` | 첫 접속 튜토리얼 활성화 |
| `/raid tutorial disable` | 비활성화 |
| `/raid tutorial reset <플레이어>` | 대상에게 튜토리얼 다시 시작 |
| `/raid tutorial skip <플레이어>` | 진행 중 튜토리얼 완료 처리 |

## OP: TaCZ 반동 배수

```mcfunction
/taczrecoil
/taczrecoil 2
/taczrecoil 0.5
/taczrecoil reset
```

현재값 조회·2배·절반·기본 1배의 예입니다. 0~100 범위를 지원하며 TaCZ 방어구 모드의 기능입니다. [반동과 파츠 표시](Recoil-and-Part-Stats)
