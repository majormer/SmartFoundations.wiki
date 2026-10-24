[English](Grid-Scaling) · [Deutsch](de-Grid-Scaling) · [Español](es-Grid-Scaling) · [Français](fr-Grid-Scaling) · [Italiano](it-Grid-Scaling) · [日本語](ja-Grid-Scaling) · [한국어](ko-Grid-Scaling) · [Polski](pl-Grid-Scaling) · [Português (Brasil)](pt-BR-Grid-Scaling) · [Русский](ru-Grid-Scaling) · [Türkçe](tr-Grid-Scaling) · [简体中文](zh-Hans-Grid-Scaling) · [繁體中文](zh-Hant-Grid-Scaling) · [Български](bg-Grid-Scaling) · [Magyar](hu-Grid-Scaling) · [Norsk](no-Grid-Scaling) · [Українська](uk-Grid-Scaling) · [Tiếng Việt](vi-Grid-Scaling) · [العربية](ar-Grid-Scaling) · [فارسی](fa-Grid-Scaling) · [ไทย](th-Grid-Scaling)

> 공통 스크린샷에는 영어 인터페이스가 표시됩니다.

# 그리드 스케일링

그리드 스케일링은 주요 Smart! 기능입니다. 하나의 빌드 건 미리보기를 여러 건설 가능 항목으로 만들 수 있습니다.

다음 용도로 사용하세요:

- 큰 토대 패드.
- 기계 열.
- 저장고 벽.
- 반복되는 벽, 경사로, 장벽 및 기타 간단한 건설 가능 항목.

![그리드 수와 이에 해당하는 토대 미리보기](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

## 사용 방법

1. 건설 가능 항목을 장착합니다.
2. 첫 번째 건설 가능 항목을 배치할 위치를 조준합니다.
3. 미리보기가 원하는 레이아웃과 일치할 때까지 X, Y 또는 Z를 증가시킵니다.
4. 한 번 클릭하여 전체 그리드를 건설합니다.

Smart!는 확정하기 전에 전체 미리보기를 표시합니다. 모든 복사된 건설 가능 항목은 재료를 소모합니다.

## 패널, 휠 및 키보드 제어

- **패널:** **K → 스케일링**을 열고, X/Y/Z **그리드** 수를 입력한 후 각 축의 방향 버튼을 사용하세요. 즉시 배치 편집이 꺼져 있으면 **적용**을 누르세요.
- **마우스 휠:** `X`을 누른 상태에서 X, `Z`을 누른 상태에서 Y, 또는 `X + Z`을 누른 상태에서 Z를 조정한 후 스크롤하세요.
- **숫자 키패드:** X에는 `8/5`, Y에는 `6/4`, Z에는 `9/3`를 사용하세요.

런타임 HUD는 그리드와 활성 조정을 보고합니다. 플레이어 기준은 세계 제어 항목이 방향을 선택하는 방식을 변경합니다; 패널은 그리드 X/Y/Z를 유지합니다. [제어](ko-Controls) 및 [변형](ko-Transforms)을 참조하세요.

## X, Y 및 Z 이해하기

| 축 | 쉬운 설명 |
|------|-------------------|
| X | 시작 건설 가능 항목에서 앞/뒤 |
| Y | 시작 건설 가능 항목에서 좌/우 |
| Z | 위/아래 층 |

정확한 방향은 건설 가능 항목의 회전을 따릅니다. 홀로그램을 회전시키면 그리드도 함께 회전합니다.

## 음수 값

패널의 축별 +/− 방향 버튼이나 해당 방향 제어 항목을 사용하여 그리드를 반대 방향으로 확장하세요. 이는 시작점이 레이아웃의 반대편에 있고 그리드가 사용자 쪽으로 자라나길 원할 때 유용합니다.

전체적인 리프트 배치 워크플로우는 [컨베이어 리프트 그리드](ko-Conveyor-Lift-Grids)를 참조하세요.

## 선택된 형태 및 특수 축

컨베이어 리프트 Mk.1–Mk.6은 첫 번째 끝점, 높이 및 상단 방향을 선택한 후 반복할 수 있습니다. 복사본은 리프트의 형태와 흐름을 유지하며, 각각 적합한 기본 게임 부착물이 필요합니다. 기본 게임 기둥은 복사본과 간격에 허용된 기울기를 사용합니다. 파이프라인 및 하이퍼튜브 벽 지지대는 수직 구간을 포함하여 선택된 부모 회전을 따릅니다. 화살표와 플레이어 기준 제어 항목은 동일한 프레임을 사용하며; 패널은 X/Y/Z 필드를 유지합니다.

빔은 선택된 길이와 모드를 유지하고, 사다리는 기본 게임 세그먼트 간격을 유지하며, 점프 패드는 선택된 발사 각도를 유지합니다. 표지판 그리드는 **자동 / 없음** 지지대를 제공합니다; 일반 넛지를 사용하여 위치를 지정하세요. 기본 게임 장착 및 배치 권한은 여전히 적용됩니다.

## 대형 그리드

Smart!는 대규모 스케일링을 위해 설계되었습니다. 지원되는 경우 큰 미리보기는 더 가벼운 표현을 사용하며, 그리드를 확장하면 새로운 부분만 추가됩니다. 이미 배치한 항목은 전체 미리보기가 다시 그려지지 않고 그대로 유지됩니다. 매우 큰 그리드로 바로 점프하면 모든 것이 한 번에 나타나면서 멈추는 대신, 잠시 동안 점진적으로 채워집니다. (극도로 큰 그리드는 여전히 게임 엔진이 한 번에 처리할 수 있는 양에 따라 제한됩니다. Smart!는 해당 한계에 가까워지면 경고합니다. 배치가 한 번의 클릭으로 게임이 수용하기에 너무 큰 경우, Smart!는 이제 조용히 실패하는 대신 "배치 크기 초과" 메시지로 거부합니다. 미리보기는 그대로 유지되므로, 스케일을 한두 단계 줄이고 배치한 후 거기서부터 그리드를 계속 진행하세요.)

## 지원되는 건설물

Smart!는 크기가 명확하고 일반적인 배치 동작을 가진 표준 건설물과 가장 잘 작동합니다. 일부 특수한 Satisfactory 홀로그램은 더 복잡하며 전용 Smart! 지원이 필요할 수 있습니다.

기둥형 건설물도 스케일링됩니다 — 컨베이어 기둥, 파이프라인 지지대, 파이프라인 벽 지지대 — 그리고 Smart!는 전체 라인에 걸쳐 높이(및 파이프라인 지지대의 상단 각도)를 유지합니다. 지지대 라인을 스케일링할 때, Smart!는 그 사이의 벨트 또는 파이프 경로도 건설할 수 있습니다. [자동 연결](ko-Auto-Connect)을(를) 참조하세요.

단면 및 양면 벽 부착형 전신주 Mk.1-Mk.3은 1m 기본 간격으로 그리드 스케일링을 지원합니다. 전력 미리보기는 각 전신주 면의 연결 용량을 준수합니다.

건설물이 올바르게 스케일링되지 않으면, 먼저 더 작은 테스트를 시도하고 이슈에 건설물 이름을 보고하세요.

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
