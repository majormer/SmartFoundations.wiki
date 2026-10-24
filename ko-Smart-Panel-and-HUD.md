[English](Smart-Panel-and-HUD) · [Deutsch](de-Smart-Panel-and-HUD) · [Español](es-Smart-Panel-and-HUD) · [Français](fr-Smart-Panel-and-HUD) · [Italiano](it-Smart-Panel-and-HUD) · [日本語](ja-Smart-Panel-and-HUD) · [한국어](ko-Smart-Panel-and-HUD) · [Polski](pl-Smart-Panel-and-HUD) · [Português (Brasil)](pt-BR-Smart-Panel-and-HUD) · [Русский](ru-Smart-Panel-and-HUD) · [Türkçe](tr-Smart-Panel-and-HUD) · [简体中文](zh-Hans-Smart-Panel-and-HUD) · [繁體中文](zh-Hant-Smart-Panel-and-HUD) · [Български](bg-Smart-Panel-and-HUD) · [Magyar](hu-Smart-Panel-and-HUD) · [Norsk](no-Smart-Panel-and-HUD) · [Українська](uk-Smart-Panel-and-HUD) · [Tiếng Việt](vi-Smart-Panel-and-HUD) · [العربية](ar-Smart-Panel-and-HUD) · [فارسی](fa-Smart-Panel-and-HUD) · [ไทย](th-Smart-Panel-and-HUD)

> 공통 스크린샷에는 영어 인터페이스가 표시됩니다.

# Smart 패널 및 HUD

지원되는 건설 가능한 항목을 선택한 상태에서 **K**를 누르세요. Smart의 도구는 현재 건물에 적용되는 컨트롤과 함께 하나의 창을 공유합니다.

![공유 작업 탭 및 정렬된 배치 컨트롤](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

## 작업 선택

| 탭 | 용도 |
|---|---|
| **스케일링** | **빌드 건에 선택된** 건물을 반복하고 그리드, 간격, **단차**, 엇갈림 및 회전을 편집합니다 |
| **확장** | 기존 일치하는 팩토리 모듈을 선택하고, 캡처된 **연결된 객체**를 검사하며, 이를 반복합니다 |
| **걷기(Walking)** | 연결된 경로를 조종하거나, 호환되는 기존 버스를 재개합니다 |
| **업그레이드** | 기존 인프라를 스캔하고, 티어를 선택하며, 교체 비용을 검토합니다 |
| **복원** | 그리드 프리셋 또는 캡처된 모듈을 저장/불러오기합니다 |

사용 가능한 작업은 **빌드 건에 선택된** 건물에 따라 달라집니다. 철도 선로 및 차량 경로는 걷기(Walking)를 직접 열며 일반적인 스케일링을 제공하지 않습니다. 원시 파이프 레시피는 업그레이드를 열 수 있습니다. 파이프 걷기를 시작하거나 재개하려면 먼저 일치하는 **스택 가능한 지지대**를 장착하세요.

업그레이드로 전환하면 활성 걷기(Walking)가 일시 중지됩니다. 미건설 경로를 폐기할 수 있는 작업으로 전환하면 확인을 요청합니다. 계속하기 전에 경고문을 읽으세요. 거부하면 경로가 유지됩니다.

## 배치 및 실시간 설정

스케일링은 X/Y/Z를 정렬된 열로 유지합니다. 플레이어 기준 조작이 활성화되어 있어도 이러한 필드는 건물 기준으로 유지됩니다. 색상 화살표는 실제 방향을 나타냅니다.

**배치 즉시 적용**은 배치 기하학을 제어합니다. 꺼져 있으면 그리드 및 변환을 편집한 후 **적용**을 눌러 세계 미리보기를 업데이트하세요. 적용은 아무것도 건설하지 않습니다. 닫으면 미적용 배치 편집이 폐기됩니다. **초기화**는 배치 컨트롤을 초기화합니다.

연결 환경 설정, 생산 레시피 및 해당 **기본** 건물 컨트롤은 **실시간 설정**입니다. 예를 들어, 파이프 라우팅을 변경하면 미리보기가 즉시 재구성되며, 벽 지지대 회전은 지지대 자체를 변경합니다. 이들은 별도로 표시되며 배치 적용 버튼을 기다리지 않습니다. FICSIT 빌드 건을 발사하기 전에 미리보기와 재료 **비용**을 확인하세요.

## 도움말 및 창 위치

건물 또는 섹션 레이블 옆의 작은 **?** 버튼 위에 마우스를 올리면 도움말이 표시됩니다. 클릭하여 세부 정보를 확장 상태로 유지하고, 다시 클릭하여 접으세요. 각 작업은 자체 워크플로우를 설명합니다.

마우스 왼쪽 버튼으로 제목 표시줄을 드래그하거나 기존 오른쪽 버튼 드래그 제스처를 사용하세요. 수동으로 이동한 패널은 저장 데이터 간에 위치를 기억합니다. 모드 설정에서 위치 재설정 옵션을 제공합니다.

## 건설 중 HUD

HUD에는 활성 값, 색상으로 구분된 그리드 수 및 관련 조작 힌트가 표시됩니다. **제어: 건물 기준** 또는 **제어: 플레이어 기준**은 휠 및 방향 키의 동작 방식을 나타냅니다. 이 레이블은 선택된 시각적 테마가 아닌 조작 방식을 설명합니다.

걷기(Walking) 중에는 HUD가 경로 유형과 현재 세그먼트를 식별합니다. 힌트는 전진, 회전, 상승과 같은 경로 조작으로 변경됩니다. 재할당된 조작은 힌트에 반영됩니다.

![단일 완료 / 잠금 작업이 포함된 공유 HUD 및 카메라 편집기](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/layout-editor.png)

## HUD 이동, 크기 조정 및 테마 변경

기본적으로 **F8**을 눌러 레이아웃 **편집 모드**에 진입하거나, 모드 설정에서 **재개 후 HUD 레이아웃 편집**을 선택하세요. HUD 제목 표시줄을 드래그하여 이동하고, 크기 조정 핸들 또는 배율 필드를 사용하여 크기를 변경하세요. 6가지 테마 중 하나를 선택할 수 있으며, 기존 다국어 글꼴 집합은 유지됩니다.

Smart Camera가 설치되면 동일한 편집 세션에 카메라 창이 포함됩니다. **완료 / 잠금**은 대기 중인 HUD 및 카메라 레이아웃 편집 내용을 함께 저장합니다. **취소** 또는 Esc를 누르면 대기 중인 편집 내용이 폐기됩니다. 편집기가 닫히면 일반 건물 입력 및 일반적인 스케일링 HUD가 복원됩니다.

HUD의 외관 및 패널 위치는 **설치된 모든 세이브에 적용**됩니다. 카메라 편집기의 '모든 세이브 / 이 세이브' 선택기는 카메라 설정에만 적용됩니다. **HUD 외관 초기화**를 누르면 HUD 기본값으로 복원됩니다. 편집 모드 밖에서는 HUD가 잠겨 있어 건물 클릭을 가로채지 않습니다.

[조작](ko-Controls), [Smart 걷기(Walking)](ko-Smart-Walking), [Smart 업그레이드](ko-Smart-Upgrade), [Smart 복원](ko-Smart-Restore) 및 [Smart Camera](ko-Smart-Camera)을(를) 참조하세요.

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
