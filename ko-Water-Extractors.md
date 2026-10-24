[English](Water-Extractors) · [Deutsch](de-Water-Extractors) · [Español](es-Water-Extractors) · [Français](fr-Water-Extractors) · [Italiano](it-Water-Extractors) · [日本語](ja-Water-Extractors) · [한국어](ko-Water-Extractors) · [Polski](pl-Water-Extractors) · [Português (Brasil)](pt-BR-Water-Extractors) · [Русский](ru-Water-Extractors) · [Türkçe](tr-Water-Extractors) · [简体中文](zh-Hans-Water-Extractors) · [繁體中文](zh-Hant-Water-Extractors) · [Български](bg-Water-Extractors) · [Magyar](hu-Water-Extractors) · [Norsk](no-Water-Extractors) · [Українська](uk-Water-Extractors) · [Tiếng Việt](vi-Water-Extractors) · [العربية](ar-Water-Extractors) · [فارسی](fa-Water-Extractors) · [ไทย](th-Water-Extractors)

> 공통 스크린샷에는 영어 인터페이스가 표시됩니다.

# 물 추출기

물 추출기는 수평 Smart 그리드, 확장 및 복원을 지원합니다. 대상 위치는 유효한 물 배치 상태를 유지해야 합니다.

## 행 스케일링 또는 확장

물 추출기를 선택하고 수평 레이아웃을 위해 X/Y 그리드 수와 간격을 사용하세요. 확장하려면 일치하는 추출기를 장착한 채 기존 추출기를 조준한 후, 건설하기 전에 복사된 추출기와 지원되는 파이프 연결을 검사하세요. 방향 및 캡처된 모듈 제어에 대해서는 [확장](ko-Extend)을(를) 참조하세요.

각 하위 항목은 Smart 스케일링에 의해 이미 적용된 수심 및 지형 검사를 사용합니다. 첫 번째 추출기가 유효하다고 해서 다른 대상 위치가 유효한 것은 아닙니다. 행을 얕은 물이나 지형으로 이동하면 유효하지 않게 될 수 있습니다.

![수평 스케일링 컨트롤 옆에 있는 수평 2개 추출기 Smart 미리보기로, 수직 반복이 비활성화되어 있습니다.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-horizontal-grid.png)

이 **2×1×1** 미리보기는 실제 물 속에서 두 개의 물 추출기를 수평으로 반복합니다. 두 대상 모두 배치 유효성 검사를 통과했으며, **그리드 Z** 및 **간격 Z**가 비활성화되어 있습니다. 파란색 미리보기는 아직 건설되지 않은 상태이며, 파이프 매니폴드는 표시되지 않습니다. 이 예시에서는 전력 데이지 체이닝이 활성화되어 있습니다.

## 출구 연결

추출기 그리드를 수평으로 배치한 뒤 출구에 맞춰 파이프라인 접합부를 같은 수만큼 한 줄로 정렬하세요. 파이프 자동 연결을 켠 상태에서 건설 전에 짧은 분기와 공용 파이프라인을 확인하세요. 전체 경로가 물가와 바위에 겹치지 않게 하세요. 일반 배치 규칙과 자재 비용이 적용됩니다.

![수평으로 반복 배치한 물 추출기 두 대를 자동 연결의 짧은 분기로 하나의 공용 파이프라인에 연결했습니다.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-connected-manifold.png)

수평으로 반복 배치한 물 추출기 두 대를 자동 연결의 짧은 분기로 하나의 공용 파이프라인에 연결했습니다.

이 예시는 연결된 배치를 보여 줍니다. 추출기를 가동하려면 전력을 공급하세요.

## 조작법 선택

수평 그리드의 경우 **K → 스케일링**을 열고 **그리드 X/Y** 및 **간격 X/Y**를 입력하거나 [휠 및 숫자 패드 스케일링 조작법](ko-Controls)을(를) 사용하세요. 런타임 HUD는 그리드와 활성 간격을 보고하며, 세계 미리보기는 모든 추출기가 배치될 위치를 보여줍니다. 수직 그리드 제어는 다른 물 층을 활성화하지 않습니다.

확장(Extend)을 사용하려면, 해당 레시피가 장착된 상태에서 호환되는 기존 추출기를 조준한 후, 패널 또는 월드 컨트롤을 사용하여 캡처된 행을 조정하세요. 저장된 모듈의 경우 아래 복원(Restore) 워크플로우를 사용하세요. 모든 경우에서 빌드 건을 발사하기 전에 각 대상 위치와 파이프 라우팅을 확인하세요.

## 저장된 배치 복원

지원되는 확장(Extend) 레이아웃을 모듈로 캡처한 후, **K → 복원(Restore) → 모듈(Modules) → 모듈 불러오기(Load Module)**를 사용하여 다시 미리보기를 확인하세요. 모든 대상 위치와 전체 재료 비용을 재확인하세요. 복원(Restore) 시에도 물 배치 유효성 검사가 수행됩니다.

물 추출기는 수평 상태로 유지됩니다: 수직 그리드 및 수직 확장(Extend)/복원(Restore) 레이어는 제외됩니다. 다른 자원 추출기는 이 지원으로 인해 자유 배치 스케일링을 얻지 않습니다. 대신 채굴기는 원래 자원 노드에서 [Smart 업그레이드](ko-Smart-Upgrade)를 사용할 수 있습니다.

---

_마지막 업데이트: 2026-10-22 · Smart! v35.0.0 / Smart Camera v2.0.0 (릴리스 초안)_

---

<!-- localized-navigation -->

**Smart!**

[홈](ko-Home) · [빠른 시작](ko-Quick-Start) · [동영상 및 튜토리얼](ko-Videos-and-Tutorials) · [조작법](ko-Controls) · [컨트롤러 및 Steam Deck](ko-Controller-and-Steam-Deck) · [Smart 패널 및 HUD](ko-Smart-Panel-and-HUD) · [FAQ](ko-FAQ) · [기능 갤러리](ko-Feature-Gallery) · [건설물 갤러리](ko-Buildable-Gallery)

**기능**

[Smart 보조](ko-Smart-Assistance) · [그리드 스케일링](ko-Grid-Scaling) · [변형](ko-Transforms) · [자동 연결](ko-Auto-Connect) · [리프트 보조 자동 연결](ko-Lift-Assisted-Auto-Connect) · [컨베이어 리프트 그리드](ko-Conveyor-Lift-Grids) · [물 추출기](ko-Water-Extractors) · [청사진](ko-Blueprints) · [확장](ko-Extend) · [Smart 걷기](ko-Smart-Walking) · [Smart 복원](ko-Smart-Restore) · [Smart 업그레이드](ko-Smart-Upgrade) · [Smart 해체](ko-Smart-Dismantle) · [Smart Camera](ko-Smart-Camera) · [모드 제작자를 위한 카메라 통합](ko-Smart-Camera-Integration)

**참고**

[용어집](ko-Glossary) · [지원되는 건물](ko-Supported-Buildings) · [설정 참고](ko-Settings-Reference) · [호환성 및 멀티플레이어](ko-Compatibility-and-Multiplayer) · [FAQ](ko-FAQ) · [역사 및 크레딧](ko-History-and-Credits) · [개발 지원](ko-Support-Development) · [문제 해결](ko-Troubleshooting) · [스크린샷 체크리스트](ko-Screenshot-Checklist)
