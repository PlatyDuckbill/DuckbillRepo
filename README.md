# DuckbillRepo

[![Sync plugin repository](https://github.com/PlatyDuckbill/DuckbillRepo/actions/workflows/sync.yml/badge.svg)](https://github.com/PlatyDuckbill/DuckbillRepo/actions/workflows/sync.yml)

한국 FFXIV용 **DuckbillTweak**, **DuckbillFisher**, **DuckbillCalendar**, **DuckbillDock**, **DuckbillLedger**, **DuckbillRelic**의 공용 Dalamud 설치 목록입니다.
각 플러그인은 별도로 설치·업데이트하며, 소스와 Release ZIP은 각자의 저장소에서 관리합니다.

## 설치

Dalamud 설정 → 실험적 기능 → 커스텀 플러그인 저장소에 아래 주소를 입력하고 **＋**를 누른 뒤 저장합니다.

```text
https://raw.githubusercontent.com/PlatyDuckbill/DuckbillRepo/main/pluginmaster.json
```

플러그인 설치 목록을 새로고침한 뒤 원하는 플러그인을 검색해 설치합니다.
저장소 URL을 추가하는 것만으로 플러그인이 자동 설치되지는 않습니다.

| 플러그인 | 설명 | 소스·릴리스 |
| --- | --- | --- |
| DuckbillTweak | 상점 필터, 필요 재화 계산, 공개된 입찰 결과, PvP 말풍선 | [DuckbillTweak](https://github.com/PlatyDuckbill/DuckbillTweak) |
| DuckbillFisher | 물고기 검색, 출현 일정, 미끼 준비와 낚시 기록 | [DuckbillFisher](https://github.com/PlatyDuckbill/DuckbillFisher) |
| DuckbillCalendar | 한국 서비스 주요 일정, 개인·공격대 일정과 이용권 만료일 | [DuckbillCalendar](https://github.com/PlatyDuckbill/DuckbillCalendar) |
| DuckbillDock | 고정 격자 단축바, 아이콘 선택과 명령·매크로 실행 | [DuckbillDock](https://github.com/PlatyDuckbill/DuckbillDock) |
| DuckbillLedger | 길이 어디서 들어오고 어디로 나갔는지 자동 기록 (베타) | [DuckbillLedger](https://github.com/PlatyDuckbill/DuckbillLedger) |
| DuckbillRelic | 직업별 레릭 무기·도구 진행과 남은 재료 (첫 배포 준비 중, 아직 목록에 없음) | [DuckbillRelic](https://github.com/PlatyDuckbill/DuckbillRelic) |

기존 Tweak/Fisher의 개별 `main/repo/pluginmaster.json` URL은 종료합니다.
Dalamud에 등록한 기존 개별 URL을 제거하고 위 공용 URL을 추가하세요.

## 기존 개별 저장소에서 전환

Dalamud는 설치한 플러그인의 출처 URL을 기록하므로, URL만 교체하면 기존 플러그인이 공용 저장소의 업데이트를 받지 못할 수 있습니다.

1. Dalamud 저장소 설정에서 기존 Tweak/Fisher 개별 URL을 제거하고 위 공용 URL을 등록·저장합니다.
2. 기존 URL에서 설치한 플러그인을 끄고 **플러그인만 제거**합니다. **설정·기록 삭제/초기화는 선택하지 않습니다.**
3. 삭제가 예약됐다고 표시되면 게임을 다시 시작합니다.
4. 설치 목록을 새로고침하고 공용 저장소에서 해당 플러그인을 한 번 다시 설치합니다.

같은 플러그인 이름과 설정 형식을 사용하므로 보존한 설정·기록을 계속 사용합니다. 새로 설치하는 사용자는 위 설치 안내만 따르면 됩니다.

## 업데이트가 반영되는 방식

1. 각 플러그인 저장소에서 검증한 Release ZIP과 SHA-256 파일을 공개합니다.
2. 해당 저장소의 `repo/release.json`을 새 버전의 배포 객체로 갱신합니다.
3. 이 저장소의 Actions가 매시 **17분·47분(UTC)**에 등록된 배포 객체를 확인합니다.
4. 모든 검증을 통과한 경우에만 `pluginmaster.json`과 출처 기록을 함께 커밋합니다.

평소 배포 때 이 저장소를 직접 수정할 필요는 없습니다. **Release ZIP만 올리고 개별 `repo/release.json`을 갱신하지 않으면 공용 목록도 바뀌지 않습니다.**
`release.json`은 자동화 입력인 단일 객체이며 Dalamud에 직접 등록하는 설치 목록이 아닙니다. 기존 개별 `repo/pluginmaster.json` 파일은 다시 만들지 않습니다.
GitHub 예약 실행과 raw 파일 캐시 때문에 반영이 지연될 수 있습니다. 즉시 갱신하려면
[Actions → Sync plugin repository → Run workflow](https://github.com/PlatyDuckbill/DuckbillRepo/actions/workflows/sync.yml)를 실행합니다.
이 저장소는 빌드·태그 생성·Release 공개를 대신하지 않습니다.

세부 검증과 장애 대응은 [운영 안내](docs/OPERATIONS.md)를 참고하세요.
