[English](Smart-Restore) · [Deutsch](de-Smart-Restore) · [Español](es-Smart-Restore) · [Français](fr-Smart-Restore) · [Italiano](it-Smart-Restore) · [日本語](ja-Smart-Restore) · [한국어](ko-Smart-Restore) · [Polski](pl-Smart-Restore) · [Português (Brasil)](pt-BR-Smart-Restore) · [Русский](ru-Smart-Restore) · [Türkçe](tr-Smart-Restore) · [简体中文](zh-Hans-Smart-Restore) · [繁體中文](zh-Hant-Smart-Restore) · [Български](bg-Smart-Restore) · [Magyar](hu-Smart-Restore) · [Norsk](no-Smart-Restore) · [Українська](uk-Smart-Restore) · [Tiếng Việt](vi-Smart-Restore) · [العربية](ar-Smart-Restore) · [فارسی](fa-Smart-Restore) · [ไทย](th-Smart-Restore)

> 공통 스크린샷에는 영어 인터페이스가 표시됩니다.

# Smart 복원

Smart 복원을 사용하면 Smart! 작업을 저장하여 나중에 재사용하거나, 공유하거나, 전체 공장 모듈을 매번 동일한 방식으로 다시 찍어낼 수 있습니다. 공유된 [Smart 패널](ko-Smart-Panel-and-HUD)에서 **K → 복원**을 여세요. 이 탭에는 **그리드 프리셋**과 **모듈**이라는 두 개의 하위 탭이 있습니다.

이 기능은 "이 레이아웃을 설정하는 데 오랜 시간이 걸렸는데, 어떻게 다시 불러오나요?"라는 질문에 대한 답변입니다.

![그리드 프리셋 및 모듈 하위 탭이 있는 복원 작업](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/restore.png)

## 그리드 프리셋

그리드 프리셋은 Smart 패널에서 설정한 모든 내용을 이름이 지정된 프리셋으로 저장하여 클릭 한 번으로 다시 불러올 수 있게 합니다:

- 그리드 크기 (X, Y, Z).
- 간격, 단차, 엇갈림 및 회전.
- 건물 및 선택된 생산 레시피.
- 자동 연결 설정.

그리드 프리셋 탭을 사용하여 다음을 수행할 수 있습니다:

- **패널에서 저장** — 현재 패널 설정에 이름을 지정하고 프리셋으로 저장합니다.
- **패널로 불러오기** — 저장된 프리셋을 패널로 불러와 건설 전에 미세 조정하거나 그대로 적용합니다.
- **코드 내보내기 / 코드 가져오기** — 프리셋을 코드로 공유하거나 다른 사람이 공유한 코드를 불러옵니다.

각 프리셋에는 내용(건물, 그리드, 변환, 레시피)에 대한 평이한 요약이 표시되어 한눈에 구별할 수 있습니다.

## 모듈

모듈은 벨트, 파이프, 리프트, 분배기 및 전력이 포함된 연결된 건물 단위인 전체 **확장 매니폴드**를 캡처하여 반복적으로 찍어낼 수 있게 합니다.

- Smart [Extend](ko-Extend)를 미리 보거나 건설하면 탭 상단의 **Extend 클립보드**에 저장됩니다. **모듈로 저장(Save as Module)**을 사용하면 캡처된 레이아웃을 이름이 지정된 재사용 가능한 모듈로 변환합니다.
- 저장된 모듈을 재구성하려면 **모듈 불러오기(Load Module)**를 사용하십시오. 빌드 건은 소스 건물을 자동으로 열고 실시간 미리보기를 표시할 수 있으며, 여기서 **스탬프(stamp)**(발사하여 반복 배치) 및 **스크롤로 스케일링(scroll to scale)**을 즉시 수행할 수 있습니다.
- 복원된 모듈은 새로 생성된 Scaled Extend처럼 한쪽에만 고정되지 않으므로, 배치 전에 축을 따라 **양방향으로 실행 길이를 재조정(rescale)**할 수 있습니다. 한 방향으로 스크롤하면 한쪽으로 확장되고, 반대 방향으로 스크롤하면 반대쪽으로 확장됩니다.
- **코드 내보내기(Export Code) / 코드 가져오기(Import Code)**는 프리셋과 동일한 방식으로 모듈을 공유합니다.

각 모듈에는 부품 요약(벨트, 파이프, 분배기 등의 수량)이 표시되어 무엇을 재구성하는지 알 수 있습니다.

![모듈 탭에 캡처한 제작기 배치와 해당 저장 항목이 원본 건물 옆에 표시됩니다.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/saved-modules-constructor.png)

모듈 탭에 캡처한 제작기 배치와 해당 저장 항목이 원본 건물 옆에 표시됩니다.

## 레이어 및 저장된 모듈

**그리드 Z**를 사용하여 저장된 모듈을 추가 층에 반복하고, **Z 간격**을 조정하여 층 간 간격을 조절하세요. 각 레이어는 일반적인 재료 비용으로 캡처된 공장 및 인프라를 재구성합니다.

스케일링된 확장 후 저장하면 **완전한 모듈 하나**가 캡처되어 복원에서 다시 반복할 수 있습니다. 이전 모듈에 추가 전봇대/케이블이 포함되어 있거나 케이블 끝점을 식별할 수 없는 경우, 작동하는 레이아웃에서 다시 캡처하세요. 기존 저장된 레이아웃은 자동으로 재작성되지 않습니다.

파이프 바닥 구멍은 캡처된 상단 및 하단 부착물을 올바른 층에 유지합니다. 전력 케이블은 각 출구 면과 사용 가능한 슬롯을 보존합니다. 일반 게임 범위를 초과하는 케이블은 복원 미리보기를 무효화합니다. 건설 전에 간격을 줄이거나 레이아웃을 조정하세요. 변경된 소스 레이아웃이나 재료 견적은 소스를 다시 선택해야 할 수도 있습니다.

물 추출기 모듈은 수평 상태를 유지하며 모든 하위 항목에 대해 수심과 지형을 검증합니다. 관련 경로 지지대는 캡처된 배치를 유지합니다. 복원은 다른 모드의 공장 건물을 임의로 복제하는 기능을 활성화하지 않습니다.

**패널에 불러오기**는 편집 가능한 배치 값을 불러오며, 저장된 그리드를 건설하지는 않습니다. **모듈 불러오기**는 캡처된 레이아웃을 배치할 수 있도록 준비합니다. 건설하기 전에 선택한 항목의 요약과 자재 견적을 확인하세요.

## 패널 및 월드 제어

**K → 복원**을 사용하여 레이아웃을 저장, 선택, 불러오기, 가져오기 또는 내보내세요. 불러온 후 스케일링 패널 또는 휠/숫자 키패드 컨트롤을 사용하여 배치를 조정하세요. HUD에서 결과 그리드와 활성 조정 사항을 표시합니다. 표시된 비용으로 건설하려면 FICSIT 빌드 건으로 건설하세요.

패널을 다시 열지 않고 최근 적용된 복원 항목을 순환하려면 `U`을(를) 누른 상태에서 `Num 9`을(를) 눌러 다음 최근 프리셋으로 이동하거나 `Num 3`을(를) 눌러 이전 단계로 돌아가세요. [조작](ko-Controls)을(를) 참조하세요.

## 공유해도 게임 진행 단계를 건너뛰지 않습니다

공유된 프리셋과 모듈은 가져오거나 적용하기 전에 현재 잠금 해제 상태와 비교하여 확인됩니다. 아직 잠금 해제하지 않은 건물, 레시피, 벨트 또는 파이프 티어, 리프트, 분배기, 병합기, 전력 부품 또는 기타 부품이 필요한 경우, Smart!는 수동으로 배치할 수 없는 것을 건설하는 대신 이를 거부합니다.

따라서 공유된 설정을 가져오더라도 게임 진행 단계를 건너뛸 수 없습니다.

## 컨베이어 내용물 및 완료 상태

저장된 모듈은 건설 및 설정을 설명하며, 실시간 컨베이어 화물을 복제하지 않습니다. 배치 전에 전체 자원 견적을 검토하십시오. 작업이 작업 미완료 상태를 보고하면 다시 시도하기 전에 배치된 내용을 확인하십시오. 취소가 이미 수행된 건설을 되돌릴 것을 보장하지는 않습니다.

## 관련 항목

- [확장](ko-Extend) — 모듈 탭이 캡처하는 매니폴드의 기능입니다.
- [Smart 패널 및 HUD](ko-Smart-Panel-and-HUD) — 복원 탭이 위치한 곳입니다.
- [그리드 스케일링](ko-Grid-Scaling) 및 [변환](ko-Transforms) — 그리드 프리셋이 저장하는 내용입니다.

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
