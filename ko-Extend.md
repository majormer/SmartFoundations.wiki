[English](Extend) · [Deutsch](de-Extend) · [Español](es-Extend) · [Français](fr-Extend) · [Italiano](it-Extend) · [日本語](ja-Extend) · [한국어](ko-Extend) · [Polski](pl-Extend) · [Português (Brasil)](pt-BR-Extend) · [Русский](ru-Extend) · [Türkçe](tr-Extend) · [简体中文](zh-Hans-Extend) · [繁體中文](zh-Hant-Extend) · [Български](bg-Extend) · [Magyar](hu-Extend) · [Norsk](no-Extend) · [Українська](uk-Extend) · [Tiếng Việt](vi-Extend) · [العربية](ar-Extend) · [فارسی](fa-Extend) · [ไทย](th-Extend)

> 공통 스크린샷에는 영어 인터페이스가 표시됩니다.

# 확장(Extend)

확장(Extend)은 이미 작동하는 것을 복제하기 위한 기능입니다.

빈 행을 새로 짓는 대신, 기존 팩토리 모듈을 조준하면 Smart!가 해당 모듈의 다음 복제본을 미리보기로 표시합니다.

## 확장(Extend) 사용 시기

다음과 같은 경우 확장(Extend)을 사용하십시오:

- 벨트와 전력이 연결된 제작기 1대.
- 제련기 라인 구간 1개.
- 매니폴드 모듈 1개.
- 파이프라인으로 연결된 생산 블록 1개.

그런 다음 Smart!가 패턴을 계속 이어가도록 하십시오.

## 기본 사용법

1. 하나의 작동하는 모듈을 수동으로 건설하고, 빌드 건에 동일한 건물 유형을 장착하십시오.
2. **K → 확장(Extend)**을 열고 **소스 선택**을 누르십시오.
3. 패널 외부의 월드에 있는 기존 소스 건물을 클릭하십시오. 선택 중 호환되는 소스가 강조 표시됩니다. **Escape**를 누르면 선택이 취소되며, 패널 내부의 클릭은 인터페이스 처리로 유지됩니다.
4. 소스 이름, 캡처된 연결 객체 및 반복 횟수를 확인하십시오. **방향 변경**과 배치 제어 기능을 사용하여 미리보기를 조정하십시오.
5. 패널을 닫고 제안된 복제본과 자재 견적을 검토한 후, 빌드 건을 발사하여 정상적으로 건설하십시오.

소스를 선택한다고 해서 무언가가 즉시 건설되는 것은 아닙니다. 클릭을 놓치면 이전 미리보기가 유지됩니다. 소스를 교체하거나 중요한 미건설 배치를 변경할 경우, 폐기하기 전에 확인을 요청합니다. 선택된 소스는 배치가 취소되거나, 건설되거나, 레시피가 변경될 때까지 검사를 위해 고정된 상태로 유지됩니다.

**호버 단축키:** 일치하는 건물을 선택한 상태에서 기존 소스를 직접 조준하면 확장(Extend)이 자동으로 트리거됩니다. HUD가 소스를 식별하고 **확장(Extend)**에 대한 현재 패널 키를 표시합니다. 탭을 열지 않고도 이 단축키를 계속 사용할 수 있습니다.

이 탭은 호환되는 팩토리 건물과 물 추출기에 제공됩니다. 탭이 비활성화되어 있다면, 먼저 일치하는 소스 건물을 장착하십시오.

![확장(Extend) 탭은 선택된 소스와 캡처된 연결 객체를 공용 배치 제어 기능 옆에 식별하여 표시합니다.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-panel.png)

**확장(Extend)** 탭은 선택된 제련기와 그 캡처된 연결 객체를 표시합니다. **소스 선택**을 통해 다른 일치하는 건물을 선택할 수 있으며, **방향 변경**을 통해 연속되는 방향을 바꿀 수 있습니다. 기존 그리드 및 변환 제어 기능을 사용하여 제안된 복제본의 형태를 조정합니다. 실체로 표시된 소스는 제자리에 유지됩니다.

## 일반 확장(Extend) 예시

![기존 제련기 소스 옆에 하나의 활성 확장(Extend) 모듈이 있으며, 복제된 벨트와 컨베이어 지지대가 포함되어 있습니다.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-regular.png)

실체로 표시된 제련기는 기존 소스입니다. 청색의 제련기, 벨트 및 지지대는 제안된 복제본이며, HUD에는 **Extend 1×1**이라고 표시됩니다. 이는 아직 건설되지 않은 미리보기입니다.

## 방향 변경

확장(Extend)이 활성화된 상태에서, 다른 Smart 모드 키가 눌려 있지 않은 한 마우스 휠을 굴려 확장 방향을 순환할 수 있습니다.

## 패널, 휠 및 키보드 제어

**K → 확장(Extend) → 소스 선택**을 통해 명시적으로 시작하거나, 호버 단축키를 사용하십시오. 확장(Extend) 탭은 그리드 수, 간격 및 지원되는 변환을 위한 배치 제어 기능을 재사용합니다. [그리드 스케일링](ko-Grid-Scaling)과 동일한 휠/숫자 키패드 제어 기능을 사용할 수도 있습니다. 수정 키를 누르지 않은 상태에서 휠을 굴리면 확장 방향이 선택됩니다. 런타임 HUD는 경로(run)/행과 활성 조정 항목을 식별하므로, 건설 전에 무엇이 변경될지 확인할 수 있습니다.

## 스케일링된 확장(Scaled Extend)

스케일링된 확장은 확장(Extend)과 그리드 제어 기능을 결합합니다. 동일한 모듈의 여러 복제본이나 여러 행을 원할 때 사용하십시오.

X는 경로(run) 수, Y는 추가 행 수, **Z는 수직 층** 수에 사용합니다. Z 간격은 층 사이의 거리를 조정합니다. 각 층은 캡처된 수평 팩토리 및 물류 레이아웃을 반복하지만, Smart!는 층 간 벨트나 파이프를 자동으로 연결하지는 않습니다.

간격, 단차(Steps) 및 수평 회전을 사용하여 결과를 조정할 수 있습니다. 건설 전에 각 층을 확인하십시오.

### 스케일링된 확장 예시

![동일한 기존 제련기 소스 옆에 세 개의 활성 스케일링된 확장 모듈이 있습니다.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-scaled.png)

동일한 소스가 이제 컨베이어 경로와 지지대를 포함하여 세 개의 청색 모듈 복제본을 생성합니다. HUD에는 **Extend 3×1**이라고 표시되며, 자재 견적은 복제본 수에 따라 증가합니다. 실체로 표시된 소스는 제자리에 유지됩니다.

## 물 추출기

[물 추출기](ko-Water-Extractors)는 수평 확장(Extend) 및 복원(Restore)을 지원합니다. 모든 하위 항목은 스케일링에 사용되는 것과 동일한 수심 및 지형 검사를 통과해야 합니다. 이는 수직 물 추출기 그리드나 다른 자원 추출기의 자유 배치를 활성화하지는 않습니다.

## 확장(Extend)이 복제하는 항목

소스 모듈 및 현재 지원 범위에 따라 확장(Extend)은 다음을 복제할 수 있습니다:

- 건물.
- 벨트 및 리프트.
- 분배기 및 병합기.
- 파이프 및 접합부.
- 연결된 컨베이어 바닥, 스택 가능, 벽 및 천장 지지대, 그리고 파이프라인 바닥, 스택 가능 및 벽 지지대.
- 레시피.
- 전력 연결.

건설 전 항상 미리보기를 확인하십시오. 지원되는 연결된 부품만 복제되며, 근처의 객체는 자동으로 모듈의 일부가 되지 않습니다. 복제본은 캡처된 지지대 포즈와 선택된 설정을 유지합니다.

복사된 레시피, 동력 조각, 소머슬룹은 배치하는 플레이어의 인벤토리를 사용합니다. 이미 설치된 항목은 유지되지만, 조각이나 소머슬룹이 부족하면 복사된 기계에 설치된 항목 수가 줄어들 수 있습니다.

리스닝 서버에서는 클라이언트의 확장 또는 복원 설정 및 건설 상태가 호스트의 빌드 건에 선택된 미리보기와 분리되어 유지됩니다. 두 플레이어 모두 동일한 Smart! 버전을 사용해야 합니다.

## 곡선 및 불완전한 작업

곡선형 Extend는 모듈을 소스나 이전 복제본 위에 다시 배치할 수 없습니다. HUD이 이전 복제본과의 겹침을 보고하면 개수를 줄이거나 회전, 간격 또는 단차(Steps)를 변경하십시오. 이 검사는 모듈의 반복 배치를 방지하기 위한 것이며, 일반적인 충돌 감지기는 아닙니다.

복제본은 기존 컨베이어의 화물을 복제하지 않습니다. 견적된 자원과 결과 연결을 확인하십시오. 작업이 작업 미완료 상태를 보고하면 반복하기 전에 월드를 확인하십시오. 이미 완료된 부분이 남아 있을 수 있습니다.

## 캡처된 레이아웃 확인

확장은 캡처된 경로 형태를 보존합니다. 반복하기 전에 연결된 모듈 전체와 기계 본체를 모두 확인하십시오. 반복 간격이 레이아웃에 비해 너무 작으면 긴 소스 파이프나 벨트가 인접한 복사본과 교차할 수 있습니다.

연결된 공장 레이아웃 예시는 [기능 갤러리](ko-Feature-Gallery)를 참조하세요.

---

_마지막 업데이트: 2026-11-02 · Smart! v35.1.0 / Smart Camera v2.0.0_

---

<!-- localized-navigation -->

**Smart!**

[홈](ko-Home) · [빠른 시작](ko-Quick-Start) · [동영상 및 튜토리얼](ko-Videos-and-Tutorials) · [조작법](ko-Controls) · [컨트롤러 및 Steam Deck](ko-Controller-and-Steam-Deck) · [Smart 패널 및 HUD](ko-Smart-Panel-and-HUD) · [FAQ](ko-FAQ) · [기능 갤러리](ko-Feature-Gallery) · [건설물 갤러리](ko-Buildable-Gallery)

**기능**

[Smart 보조](ko-Smart-Assistance) · [그리드 스케일링](ko-Grid-Scaling) · [변형](ko-Transforms) · [자동 연결](ko-Auto-Connect) · [리프트 보조 자동 연결](ko-Lift-Assisted-Auto-Connect) · [컨베이어 리프트 그리드](ko-Conveyor-Lift-Grids) · [물 추출기](ko-Water-Extractors) · [청사진](ko-Blueprints) · [확장](ko-Extend) · [Smart 걷기](ko-Smart-Walking) · [Smart 복원](ko-Smart-Restore) · [Smart 업그레이드](ko-Smart-Upgrade) · [Smart 해체](ko-Smart-Dismantle) · [Smart Camera](ko-Smart-Camera) · [모드 제작자를 위한 카메라 통합](ko-Smart-Camera-Integration)

**참고**

[용어집](ko-Glossary) · [지원되는 건물](ko-Supported-Buildings) · [설정 참고](ko-Settings-Reference) · [호환성 및 멀티플레이어](ko-Compatibility-and-Multiplayer) · [FAQ](ko-FAQ) · [역사 및 크레딧](ko-History-and-Credits) · [개발 지원](ko-Support-Development) · [문제 해결](ko-Troubleshooting) · [스크린샷 체크리스트](ko-Screenshot-Checklist)
