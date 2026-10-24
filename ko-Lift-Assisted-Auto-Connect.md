[English](Lift-Assisted-Auto-Connect) · [Deutsch](de-Lift-Assisted-Auto-Connect) · [Español](es-Lift-Assisted-Auto-Connect) · [Français](fr-Lift-Assisted-Auto-Connect) · [Italiano](it-Lift-Assisted-Auto-Connect) · [日本語](ja-Lift-Assisted-Auto-Connect) · [한국어](ko-Lift-Assisted-Auto-Connect) · [Polski](pl-Lift-Assisted-Auto-Connect) · [Português (Brasil)](pt-BR-Lift-Assisted-Auto-Connect) · [Русский](ru-Lift-Assisted-Auto-Connect) · [Türkçe](tr-Lift-Assisted-Auto-Connect) · [简体中文](zh-Hans-Lift-Assisted-Auto-Connect) · [繁體中文](zh-Hant-Lift-Assisted-Auto-Connect) · [Български](bg-Lift-Assisted-Auto-Connect) · [Magyar](hu-Lift-Assisted-Auto-Connect) · [Norsk](no-Lift-Assisted-Auto-Connect) · [Українська](uk-Lift-Assisted-Auto-Connect) · [Tiếng Việt](vi-Lift-Assisted-Auto-Connect) · [العربية](ar-Lift-Assisted-Auto-Connect) · [فارسی](fa-Lift-Assisted-Auto-Connect) · [ไทย](th-Lift-Assisted-Auto-Connect)

> 공통 스크린샷에는 영어 인터페이스가 표시됩니다.

# 리프트 지원 자동 연결

분배기 또는 병합기가 기계 연결 위치보다 위나 아래에 있을 때 리프트를 사용하세요. Smart는 리프트를 사용하여 높이 차이를 처리하고 기계 연결 벨트 레벨을 유지할 수 있습니다.

| 팩토리 연결 옵션 | 결과 |
|---|---|
| **벨트 전용** | 일반 벨트 라우팅; 기본값 |
| **분배기 위치의 리프트** | 분배기/병합기 옆에 리프트를 배치하고 기계까지 평평한 벨트로 연결 |
| **건물 위치 리프트** | 건물 옆에 리프트를 배치하고 분배기에서 평평한 벨트로 연결 |

## 예시: 제조기 입력 라인

1. 제조기 열을 배치하고 호환되는 분배기를 선택합니다.
2. **K → 스케일링**을 열고 벨트 자동 연결을 활성화합니다.
3. **팩토리 연결**에서 리프트 위치를 선택합니다.
4. 그리드 수, 간격, 엇갈림 및 Z 스케일링을 사용하여 분배기를 원하는 입력 높이와 거리에 배치합니다.
5. 건설 전에 각 리프트, 평평한 벨트, 흐름 화살표 및 전체 재료 비용을 확인합니다.

동일한 선택 사항이 호환되는 병합기/출력 레이아웃에도 적용됩니다. 기존 포트 선택 규칙이 여전히 적합한 포트를 결정합니다. 리프트 위치를 선택한다고 해서 근처의 모든 기계 포트에 연결을 요청하는 것은 아닙니다.

기본 게임의 직접 도킹과 일치하는 경우 불필요한 벨트와 그 비용을 생략합니다. 그렇지 않으면 새 벨트와 리프트 비용을 지불해야 합니다. 잠금 해제, 부착 규칙, 기본 형식 제한 및 가용 자원은 여전히 적용됩니다. 안전하게 건설할 수 없는 경로가 이러한 규칙을 우회할 수 있는 권한을 주는 것은 아닙니다.

전역 기본값은 벨트 자동 연결 아래에 있으며, 현재 건설의 연결 옵션은 패널에서 실시간으로 확인할 수 있습니다. [자동 연결](ko-Auto-Connect), [설정 참고](ko-Settings-Reference) 및 [컨베이어 리프트 그리드](ko-Conveyor-Lift-Grids)를 참조하세요.

## 조작 및 피드백

리프트 위치 선택은 패널 또는 모드 설정 옵션이며 휠 모드가 아닙니다. 현재 미리보기를 위해 **K → 스케일링 → 팩토리 연결**을 사용하거나, 기본값을 위해 모드 설정의 벨트 자동 연결을 사용하세요. 패널 또는 휠/숫자 패드 [스케일링](ko-Grid-Scaling) 및 [변형](ko-Transforms) 컨트롤을 통해 분배기 그리드를 배치하세요. 호환되는 분배기에서 연결 설정을 열려면 `U`를 누르세요.

HUD는 그리드 및 변형 값을 보고하며, 월드 미리보기는 제안된 벨트, 리프트 및 흐름 화살표를 표시해야 합니다. 건설 전에 전체 비용이 표시됩니다. 떠 있는 분배기 미리보기만으로 유효한 리프트 경로를 추론하지 마세요.

## 리프트 위치 비교

같은 구도로 촬영한 측면 이미지로 동일한 제작기 두 대와 높이 배치된 분배기 그리드를 보여 줍니다. 청록색 부분은 연결 예정 미리보기이며 기계는 이미 건설되어 있습니다.

![건물 쪽 리프트: 제작기 입력 옆의 수직 리프트와 높은 분배기에서 이어지는 수평 벨트입니다.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-building-side.png)

**건물 쪽 리프트:** 리프트는 제작기 입력 옆에 배치됩니다. 수평 벨트가 높은 곳의 분배기에서 리프트 상단까지 이어집니다.

![분배기 쪽 리프트: 분배기 아래의 수직 리프트와 제작기 입력으로 향하는 낮은 수평 벨트입니다.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-distributor-side.png)

**분배기 쪽 리프트:** 리프트가 분배기 아래에 배치됩니다. 기계로 이어지는 수평 연결은 낮은 입력 높이를 따라갑니다. 아직 건설되지 않은 미리보기이므로 건설 전에 전체 자재 비용을 확인하세요.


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
