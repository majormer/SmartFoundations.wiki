[English](Smart-Walking) · [Deutsch](de-Smart-Walking) · [Español](es-Smart-Walking) · [Français](fr-Smart-Walking) · [Italiano](it-Smart-Walking) · [日本語](ja-Smart-Walking) · [한국어](ko-Smart-Walking) · [Polski](pl-Smart-Walking) · [Português (Brasil)](pt-BR-Smart-Walking) · [Русский](ru-Smart-Walking) · [Türkçe](tr-Smart-Walking) · [简体中文](zh-Hans-Smart-Walking) · [繁體中文](zh-Hant-Smart-Walking) · [Български](bg-Smart-Walking) · [Magyar](hu-Smart-Walking) · [Norsk](no-Smart-Walking) · [Українська](uk-Smart-Walking) · [Tiếng Việt](vi-Smart-Walking) · [العربية](ar-Smart-Walking) · [فارسی](fa-Smart-Walking) · [ไทย](th-Smart-Walking)

> 공통 스크린샷에는 영어 인터페이스가 표시됩니다.

# Smart 걷기(Walking)

걷기(Walking)는 한 번에 하나의 세그먼트씩 연결된 경로를 생성합니다. 컨베이어 버스, 파이프, 하이퍼튜브, 철도 선로 및 차량 경로에 사용하세요. 건설 전에 경로를 미리보기하며, 새로운 건설에 대해 일반적인 재료 비용을 청구합니다.

![명확한 플랫폼에서 회전 및 상승이 포함된 3레인 파이프 걷기(Walking)](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/walking-bus.png)

## 새 경로 시작하기

1. 해당 계열에 대해 **중첩 가능 컨베이어 기둥**, **중첩 가능 파이프라인 지지대** 또는 **중첩 가능 하이퍼튜브 지지대**를 장착하세요. 철도나 차량 경로의 경우, 해당 기본 게임 건설물을 선택하세요.
2. 유효한 시작 배치 지점을 조준한 후 **K → 걷기(Walking)**을 여세요. 전용 건설물은 이 작업을 직접 엽니다.
3. 세그먼트를 추가하고 조향하세요. 전체 미리보기를 검토한 후, FICSIT 빌드 건을 발사하여 건설하세요.

## 기존 버스 재개하기

파이프나 벨트만 들고 있는 것은 진입점이 아닙니다. 기존 파이프나 벨트에서 계속하고 싶더라도 **해당 중첩 가능 지지대를 장착**하세요.

1. 패널을 닫고 해당 지지대를 장착하세요.
2. 기존 라인의 **열린 끝점**이나 끝점에 있는 호환 가능한 중첩 가능 지지대를 조준하세요.
3. 새로운 시작 지지대를 배치하지 않고 **K → 걷기(Walking)**을 여세요.
4. **재개** 요약을 확인하세요: 레인, 레벨 및 간격이 계속하려는 버스를 설명해야 합니다.
5. 건설 전에 새 경로를 진행시키고 연결을 검사하세요.

Smart는 4개의 나란히 놓인 라인, 3×3 버스 또는 호환 가능한 수동 배치 그리드와 같은 일반적인 단면을 인식할 수 있습니다. 시작은 수평이어야 하며 끝점은 열려 있고 모호하지 않아야 합니다. 벽/바닥 부착물은 제외됩니다. 점유된 끝점이나 불규칙한 배열은 유효한 재개 대상이 아닙니다. 수평 시작 이후에는 연속 경로가 상승할 수 있습니다.

기존 라인과 지지대는 그대로 유지되며, 새로운 건설에만 비용이 청구됩니다.

## 레인 추가 및 역방향 작업

재개된 버스의 레인 또는 레벨 수를 늘려 더 많은 라인을 추가하세요. 예를 들어, 4레인에서 재개하여 6레인으로 확장하면: 원래 4레인은 그대로 유지되며, Smart가 추가된 레인에 대한 누락된 시작 지지대와 새로운 경로 조각을 제공합니다. 확장은 추가 레인 2개로 제한되지 않습니다.

건설 후, 추가된 레인의 열린 시작 지점에서 재개하여 그 소스 쪽으로 역방향으로 걸으세요. 컨베이어 흐름은 레인별로 보존되며, 벨트가 반대 방향으로 움직이는 버스도 포함됩니다. 흐름 화살표를 검사하세요; 걷는 방향을 반전시켜도 기존 벨트의 수송 방향이 반전되어서는 안 됩니다.

## 조향 및 편집

| 조작 | 걷기(Walking) 작업 |
|---|---|
| 전진 / X 스케일링 | 세그먼트 추가; 감소하면 마지막 세그먼트 제거 |
| Y / Z 스케일링 | 지원되는 경우 버스 레인 / 레벨 조정 |
| 간격 | 세그먼트 전진 거리 |
| 회전 | 회전 |
| 단차 | 상승 또는 하강 |
| 엇갈림 | 측면 이동 |

기본값은 [조작](ko-Controls)을 참조하세요. 걷기(Walking)는 **세그먼트 상대적**입니다; 플레이어 기준 스케일링은 이러한 경로 의미를 변경하지 않습니다. Smart Camera는 사용자가 시작 지점에 남아 있는 동안 선행 세그먼트를 따라갈 수 있습니다.

걷기(Walking) 탭은 각 세그먼트의 **전진, 회전, 상승, 이동** 및 **미리보기 출구** 방향을 나열합니다. 이전 세그먼트를 편집하면 미리보기의 나머지 부분을 재구성할 수 있습니다. **세그먼트 편집 즉시 적용**이 꺼져 있으면, 표시된 값은 적용할 때까지 대기 상태로 유지됩니다. 티어, 경로 설정 및 지원되는 흐름/스타일 선호도와 같은 연결 옵션은 실시간으로 적용되며 별도로 표시됩니다.

![걷기(Walking) 세그먼트 표, 미리보기 방향 및 실시간 연결 옵션](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/walking-segments.png)

## 계열 규칙

- 벨트는 기본 게임의 흐름, 거리 및 경사 제한을 유지합니다. 벨트가 상승할 수 없는 곳에서는 리프트를 별도로 사용하세요.
- 파이프와 하이퍼튜브는 자체 기본 게임 라우팅 제한을 따릅니다. 컨베이어 스타일의 아이템 흐름 방향이 없습니다.
- 철도 곡선은 기본 게임 스타일 라우팅을 사용하며, **100 m 최대 길이는 전체 곡선 선로에 적용**되며, 끝점 사이의 직선 거리에만 적용되는 것이 아닙니다. 필요할 경우 회전 거리를 줄이거나 더 많은 세그먼트로 나누세요. 분리된 선로는 각각의 완충기 정지 지점을 유지합니다.
- 차량 경로는 방향이 지정된 경로입니다. 적절한 자유 끝점에 연결하고 올바른 이동 방향을 사용하세요. 완성된 경로를 차량으로 테스트하려면 기본 게임의 정거장 연결, 연료, 전력 및 필요한 일정을 제공하세요; 보이는 경로만으로는 실행 중인 수송 서비스가 아닙니다.

## 건설 또는 취소

발사하여 새 경로를 확정하세요. 누락된 재료, 오래된 끝점 또는 기본 게임에서 유효하지 않은 세그먼트는 건설을 방해합니다; 다시 시도하기 전에 미리보기를 수정하세요. 취소하거나 장비를 거두면 건설되지 않은 경로를 폐기합니다. 그 경로를 잃을 경우 작업을 전환할 때 경고가 표시됩니다.

걷기(Walking) 미리보기는 로컬에서 표시되며, 멀티플레이어에서는 건설 권한을 가진 게임 서버가 건설을 확인합니다. 기존 경로 객체는 일반적인 새티스팩토리 건물로 유지됩니다. [호환성 및 멀티플레이어](ko-Compatibility-and-Multiplayer)를 참조하세요.

## 운송 미리보기 예시

![명확한 플랫폼 위의 철도 걷기(Walking) 곡선과 접근 경로입니다.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/rail-walking.png)

명확한 플랫폼 위의 철도 걷기(Walking) 곡선과 접근 경로입니다.

![높은 측면 뷰는 직선 차량 경로 세그먼트와 곡선 연속 부분을 분리하여 보여줍니다.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/vehicle-walking.png)

높은 측면 뷰는 직선 차량 경로 세그먼트와 곡선 연속 부분을 분리하여 보여줍니다.

---

_마지막 업데이트: 2026-10-20 · Smart! v35.0.0 / Smart Camera v2.0.0 (릴리스 초안)_

---

<!-- localized-navigation -->

**Smart!**

[홈](ko-Home) · [빠른 시작](ko-Quick-Start) · [동영상 및 튜토리얼](ko-Videos-and-Tutorials) · [조작법](ko-Controls) · [컨트롤러 및 Steam Deck](ko-Controller-and-Steam-Deck) · [Smart 패널 및 HUD](ko-Smart-Panel-and-HUD) · [FAQ](ko-FAQ) · [기능 갤러리](ko-Feature-Gallery) · [건설물 갤러리](ko-Buildable-Gallery)

**기능**

[Smart 보조](ko-Smart-Assistance) · [그리드 스케일링](ko-Grid-Scaling) · [변형](ko-Transforms) · [자동 연결](ko-Auto-Connect) · [리프트 보조 자동 연결](ko-Lift-Assisted-Auto-Connect) · [컨베이어 리프트 그리드](ko-Conveyor-Lift-Grids) · [물 추출기](ko-Water-Extractors) · [청사진](ko-Blueprints) · [확장](ko-Extend) · [Smart 걷기](ko-Smart-Walking) · [Smart 복원](ko-Smart-Restore) · [Smart 업그레이드](ko-Smart-Upgrade) · [Smart 해체](ko-Smart-Dismantle) · [Smart Camera](ko-Smart-Camera) · [모드 제작자를 위한 카메라 통합](ko-Smart-Camera-Integration)

**참고**

[용어집](ko-Glossary) · [지원되는 건물](ko-Supported-Buildings) · [설정 참고](ko-Settings-Reference) · [호환성 및 멀티플레이어](ko-Compatibility-and-Multiplayer) · [FAQ](ko-FAQ) · [역사 및 크레딧](ko-History-and-Credits) · [개발 지원](ko-Support-Development) · [문제 해결](ko-Troubleshooting) · [스크린샷 체크리스트](ko-Screenshot-Checklist)
