[English](Troubleshooting) · [Deutsch](de-Troubleshooting) · [Español](es-Troubleshooting) · [Français](fr-Troubleshooting) · [Italiano](it-Troubleshooting) · [日本語](ja-Troubleshooting) · [한국어](ko-Troubleshooting) · [Polski](pl-Troubleshooting) · [Português (Brasil)](pt-BR-Troubleshooting) · [Русский](ru-Troubleshooting) · [Türkçe](tr-Troubleshooting) · [简体中文](zh-Hans-Troubleshooting) · [繁體中文](zh-Hant-Troubleshooting) · [Български](bg-Troubleshooting) · [Magyar](hu-Troubleshooting) · [Norsk](no-Troubleshooting) · [Українська](uk-Troubleshooting) · [Tiếng Việt](vi-Troubleshooting) · [العربية](ar-Troubleshooting) · [فارسی](fa-Troubleshooting) · [ไทย](th-Troubleshooting)

# 문제 해결

Discord 및 릴리스 히스토리의 더 일반적인 질문은 [FAQ](ko-FAQ)를 참조하세요.

## Smart! 제어 기능이 작동하지 않음

다음 사항을 확인하세요:

- FICSIT 빌드 건을 들고 있습니다.
- 활성 빌더블 홀로그램이 있습니다.
- Smart! 제어 기능이 여전히 옵션 > 키 바인딩 > "Smart! Mod Controls"에 바인딩되어 있습니다.
- 검색 상자나 다른 UI에 입력 중이 아닙니다.
- Smart! 모드가 활성화되어 있습니다.

기본 패널 키: `K`.

## 마우스 휠이 스케일링 대신 회전함

Smart 모드가 비활성화 상태일 때 이는 정상입니다. Smart!는 Smart 수정자나 모드 키를 누르고 있지 않는 한 마우스 휠을 기본 회전으로 남겨둡니다.

마우스 휠로 스케일링하려면:

- X를 위해 `X`을(를) 누릅니다.
- Y를 위해 `Z`을(를) 누릅니다.
- Z를 위해 `X + Z`을(를) 누릅니다.

마우스 휠로 변환을 조정하려면:

- 간격을 위해 `;`을(를) 누릅니다.
- 단차를 위해 `I`을(를) 누릅니다.
- 엇갈림을 위해 `Y`을(를) 누릅니다.
- 회전을 위해 `,`을(를) 누릅니다.

## 자동 연결이 일부 항목을 건너뜀

자동 연결은 안전하게 연결할 수 없는 경우 연결을 건너뜁니다.

이 경우 조준 중 Smart! HUD에 짧은 요약이 표시됩니다 — 예를 들어, *"2개의 벨트 연결이 건너뛰어짐: 너무 가파름"* — 연결되지 않은 항목과 그 이유를 확인할 수 있습니다. 일부 자동 연결 경로는 유효하지 않은 연결을 생략합니다. 완전히 검증된 경로를 요구하는 워크플로우는 전체 배치를 차단할 수 있습니다. 현재 미리보기 메시지와 자재 비용을 확인하세요.

벨트와 파이프는 게임에서 수동으로 배치할 수 있는 모든 곳에 연결되므로, "너무 가파름" 또는 "유효하지 않은 모양"은 컨베이어 또는 파이프가 실제로 라우팅될 수 없을 때만 표시됩니다 — 단순히 커넥터가 어색한 각도에 있어서가 아닙니다. 연결이 건너뛰어지면, 일반적으로 수동으로 벨트나 파이프를 배치해도 빌드되지 않는다는 의미입니다.

일반적인 원인:

- 자동 연결이 비활성화되었습니다.
- 티어 설정이 올바르지 않습니다.
- 커넥터가 **너무 멀리** 있습니다.
- 벨트가 빌드하기에 **너무 가파릅니다** (게임 자체가 컨베이어를 거부합니다).
- 벨트 모양이 **유효하지 않습니다** (라우팅된 곡선을 빌드할 수 없습니다).
- 커넥터 방향이 호환되지 않습니다.
- 분배기 사이의 **레인**을 완료할 수 없었습니다.
- 전신주에 빈 연결 슬롯이 없습니다.

연결이 너무 가파르거나 너무 멀어서 건너뛰어지는 경우, 그리드를 건물에서 조금 더 멀리 이동하거나 레벨 간 높이 오프셋을 줄이면 범위에 들어올 수 있습니다. 어떤 부분이 미리보기를 혼란스럽게 하는지 확인하기 위해 더 작은 테스트 레이아웃을 배치해 보세요.

## 확장이 시작되지 않음

다음 사항을 확인하세요:

- 확장이 활성화되었습니다.
- 기존 소스 건물을 조준하고 있습니다.
- 일치하는 빌더블을 들고 있습니다.
- Smart!가 확장하려는 방향에 공간이 있습니다.
- 세션 동안 Smart 자동 연결 및 확장을 비활성화하기 위해 `Num 0`을(를) 두 번 누르지 않았습니다.

## Smart 업그레이드가 멈춘 것 같거나 위험함

대규모 벨트 및 리프트 업그레이드의 경우, 업그레이드가 완료된 후 잠시 기다리세요. 컨베이어 네트워크가 안정화되는 데 시간이 걸릴 수 있습니다.

매우 큰 업그레이드 후에도 진단 결과가 여전히 좋지 않으면, 추가 복구 작업을 시도하기 전에 저장하고 다시 불러오세요.

## 파이프나 벨트를 들고 있는 동안 걷기(Walking)를 사용할 수 없음

패널을 닫고, 일치하는 **스택 가능한 지지대**를 장착하고, 열려 있는 기존 엔드포인트를 조준한 다음, **K → 걷기(Walking)**를 다시 여세요. 재개 요약을 확인하세요. 먼저 새로운 시작 지지대를 배치하지 마세요. 벽/바닥 부착물 및 모호하거나 점유된 엔드포인트는 재개된 버스를 시작할 수 없습니다. [Smart 걷기(Walking)](ko-Smart-Walking)를 참조하세요.

## 카메라가 활성화되었거나 레이아웃이 변경되지 않은 것처럼 보임

기본 메뉴에서 카메라 이미지가 숨겨집니다. 활성화 설정을 변경한 후 재개하세요. Camera 2.0에서는 명시적인 **모든 저장 파일** 편집이 현재 세계의 저장된 재정의 설정을 포함합니다. 로컬 예외를 위해 **이 저장 파일**을 선택하세요. 메뉴 설정은 즉시 저장되지만, 레이아웃/HUD 변경을 드래그한 경우 **완료 / 잠금**이 필요합니다. 공유 취소 작업은 대기 중인 레이아웃 편집을 폐기합니다. 이러한 설정에는 세계 재로드가 필요하지 않습니다.

## 문제 보고

문제를 보고할 때 다음을 포함하세요:

- 무엇을 건설하려고 했는지.
- 건설 가능한 항목의 이름.
- 그리드 크기.
- 어떤 Smart 기능이 활성화되어 있었는지.
- 자동 연결 또는 확장이 관련되었는지.
- 싱글 플레이어 또는 멀티 플레이어인지.
- 멀티 플레이어인 경우 호스트 또는 클라이언트인지.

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
