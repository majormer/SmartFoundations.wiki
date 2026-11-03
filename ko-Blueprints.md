[English](Blueprints) · [Deutsch](de-Blueprints) · [Español](es-Blueprints) · [Français](fr-Blueprints) · [Italiano](it-Blueprints) · [日本語](ja-Blueprints) · [한국어](ko-Blueprints) · [Polski](pl-Blueprints) · [Português (Brasil)](pt-BR-Blueprints) · [Русский](ru-Blueprints) · [Türkçe](tr-Blueprints) · [简体中文](zh-Hans-Blueprints) · [繁體中文](zh-Hant-Blueprints) · [Български](bg-Blueprints) · [Magyar](hu-Blueprints) · [Norsk](no-Blueprints) · [Українська](uk-Blueprints) · [Tiếng Việt](vi-Blueprints) · [العربية](ar-Blueprints) · [فارسی](fa-Blueprints) · [ไทย](th-Blueprints)

> 공통 스크린샷에는 영어 인터페이스가 표시됩니다.

# Smart! 청사진

Smart 그리드에서 저장된 청사진을 반복하고 인접한 복사본 간에 호환되는 엔드포인트를 연결하세요. 모든 복사본은 별도의 기본 청사진으로 유지되며, Smart는 일반적인 건설 비용으로 그 사이의 연결을 추가합니다.

## 연결할 부분을 설계하세요

연결하려는 가장자리에 **열린 꼬리(open tails)**를 남겨두세요: 벨트, 파이프, 하이퍼튜브 또는 철도 끝부분, 또는 방향이 지정된 차량 경로 엔드포인트. 기계 또는 분배기 포트 자체는 근처의 모든 일치하는 포트를 연결하라는 요청이 아닙니다. 명확하고 호환되는 엔드포인트를 유지하고 미리보기를 확인하세요.

1. 기본 청사진 설계소에서 반복 가능한 모듈을 저장하세요.
2. FICSIT 빌드 건에서 해당 청사진을 선택하세요.
3. 그리드를 늘리고 간격을 조정하세요.
4. 이음새 미리보기와 총 재료 비용을 확인한 후 건설하세요.

## 지원되는 이음새

| 계열 | 확인할 사항 |
|---|---|
| 벨트 | 호환되는 열린 꼬리와 아이템 흐름; 기본 길이, 곡선 및 기울기 제한 |
| 파이프 | 일치하는 열린 끝부분; 기본 라우팅 및 길이 제한 |
| 하이퍼튜브 | 호환되는 열린 끝부분; 이동을 위한 연속된 경로와 전원이 공급되는 입구 |
| 철도 선로 | 일치하는 빈 엔드포인트; 전체 스플라인 100m 제한이 있는 기본 유효 곡선 |
| 차량 경로 | 호환되는 방향이 지정된 빈 끝부분; 이동 방향 및 기본 경로 유효성 유지 |
| 전력 | 용량이 있는 일치하는 대상 소켓; 전력 자동 연결도 활성화해야 함 |

연결은 인접한 행과 열을 결합할 수 있습니다. 수직 파이프/하이퍼튜브 엔드포인트는 호환되는 스택된 복사본과 결합할 수 있습니다. 기존 내부 연결은 유지되며, 점유되었거나 모호하거나 유효하지 않은 엔드포인트는 경로를 임의로 생성할 수 있는 권한이 아닙니다.

## 리프트 꼬리를 사용하여 청사진 스택하기

적격인 열린 컨베이어 리프트 꼬리가 없으면, 스택된 복사본은 설정된 기본 **Z 간격**을 사용합니다.

리프트 꼬리가 있으면, Smart는 반대 방향을 향하고 호환되는 컨베이어 흐름을 가진 호환되는 미해결 리프트 엔드포인트를 찾습니다. **전체 그리드에 대해 하나의 공유된 Z 간격**을 사용하여 스택된 복사본을 정렬하려고 시도합니다. 기본 벨트 규칙이 허용하는 경우 연결 벨트는 약간 기울어질 수 있으며, 엔드포인트가 완전히 수평인 직선을 이룰 필요는 없습니다.

이는 각 레인별 별도의 Z 오프셋이 아니며, 모든 기계 포트를 연결하는 것도 아닙니다. 충돌하거나 모호한 꼬리는 여러 다른 층 높이를 정의할 수 없습니다. 모든 꼬리가 결합될 수 있다고 가정하기보다 선택된 간격과 이음새 미리보기를 확인하세요. 리프트 배치, 벨트 기울기, 길이, 잠금 해제 및 재료는 기본 제한을 유지합니다.

## 간격 및 설정

**건물 동작**에서 별도의 **청사진 기본 X/Y/Z 간격(m)** 값을 설정하세요. 기본값은 1m이며, 0은 맞닿는 타일링을 허용합니다. 현재 패널 간격은 청사진 세션 동안 마지막 설정이 우선합니다. 청사진을 변경하거나 장비를 거두면 설정된 기본값이 복원됩니다. 위에서 설명한 대로 리프트 꼬리 정렬은 적격인 스택된 레이아웃에 대해 공유된 Z 간격을 결정할 수 있습니다.

**청사진 이음새 자동 연결**은 일반적인 근처 벨트/파이프 자동 연결과 독립적입니다. 전력 이음새는 추가로 **전력 자동 연결**이 필요합니다. 내부 전선은 소켓 용량에 포함되며, 각 벽 부착형 전신주 면에는 자체 슬롯이 있습니다. 별도의 내부 회로는 별도로 유지됩니다.

## 소유권, 제한 및 멀티플레이어

각 복사본은 독립적으로 해체할 수 있습니다. 기본 설계소 내에서 허용되는 Smart 건설은 해당 설계소에 속합니다; Smart는 설계소가 거부하는 건물을 배치할 수 있는 권한을 부여하지 않습니다.

빌딩 동작(Building Behavior) 항목의 **청사진 배치 안전 제한**은 기본적으로 활성화되어 있습니다. 원격 멀티플레이어 클라이언트의 경우, 원본 및 모든 복제본을 포함하여 2,000개 이상의 건물로 추정되는 청사진 그리드를 차단합니다. 이 설정을 실시간으로 비활성화하여 더 큰 배치를 시도할 수 있지만, 프리징, 연결 끊김 및 실패 위험이 증가합니다. 일반적인 자원, 배치 및 건설 페이로드 검사는 여전히 적용됩니다. 배치가 거부될 경우 더 작은 섹션으로 나누어 건설하십시오.

멀티플레이어는 서버 측 검증과 일반적인 비용을 사용합니다. 변경된 엔드포인트나 부족한 자원은 이전에 유효했던 미리보기를 무효화할 수 있습니다. [자동 연결](ko-Auto-Connect) 및 [호환성 및 멀티플레이어](ko-Compatibility-and-Multiplayer)을 참조하세요.

## 스택된 리프트 꼬리 예시


![각각 제작기와 외부 리프트가 있는 공장 청사진 2개 층입니다. Smart!가 아래층 출력 리프트를 위층 입력 리프트에 연결합니다.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-factory-floors.png)

각각 제작기와 외부 리프트가 있는 공장 청사진 2개 층입니다. Smart!가 아래층 출력 리프트를 위층 입력 리프트에 연결합니다.

리프트를 공장 바닥 바깥에 배치해 기둥과 외함이 반복 배치되는 건물과 겹치지 않게 하세요. 층 경계에는 호환되는 입력 및 출력 끝단을 열어 두세요. Smart!는 이 끝단을 사용해 공통 층 간격을 정하고 복사본을 연결할 수 있습니다. 이 이미지는 연결 배치 예시이며 생산 레시피와 전력은 따로 설정해야 합니다.

## 철도 및 차량 경로 연결부

![앞쪽에서 Smart!가 가운데 선로 구간으로 철도 청사진 모듈 두 개를 연결합니다. 양쪽 바깥 끝과 두 연결부가 모두 보입니다.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-rail-seam.png)

앞쪽에서 Smart!가 가운데 선로 구간으로 철도 청사진 모듈 두 개를 연결합니다. 양쪽 바깥 끝과 두 연결부가 모두 보입니다.

연결할 각 경계에 철도의 빈 끝점을 남겨 두세요. 연결 선로는 기본 게임의 곡률 및 길이 제한을 충족해야 합니다. 겉보기에 정렬된 것만으로는 부족하므로 미리보기가 실제로 양쪽 끝에 연결되는지 확인하세요.

![방향이 있는 차량 경로 구간이 이웃한 청사진 복사본을 연결합니다. 화살표로 평행한 두 차선의 진행 방향이 서로 반대임을 알 수 있습니다.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-vehicle-seam.png)

방향이 있는 차량 경로 구간이 이웃한 청사진 복사본을 연결합니다. 화살표로 평행한 두 차선의 진행 방향이 서로 반대임을 알 수 있습니다.

차량 경로를 장착하면 방향 화살표를 볼 수 있습니다. 출발 끝을 호환되는 도착 끝에 연결하세요. 가까이 있다는 것만으로 방향성 있는 경로가 만들어지지는 않습니다. 여기의 색상은 건설 도구로 기존 경로 구간을 표시한 것이며 새 걷기 경로가 아닙니다. 이 확대 이미지는 복사본 사이의 연결부를 보여 줍니다.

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
