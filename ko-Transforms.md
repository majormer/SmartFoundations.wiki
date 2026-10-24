[English](Transforms) · [Deutsch](de-Transforms) · [Español](es-Transforms) · [Français](fr-Transforms) · [Italiano](it-Transforms) · [日本語](ja-Transforms) · [한국어](ko-Transforms) · [Polski](pl-Transforms) · [Português (Brasil)](pt-BR-Transforms) · [Русский](ru-Transforms) · [Türkçe](tr-Transforms) · [简体中文](zh-Hans-Transforms) · [繁體中文](zh-Hant-Transforms) · [Български](bg-Transforms) · [Magyar](hu-Transforms) · [Norsk](no-Transforms) · [Українська](uk-Transforms) · [Tiếng Việt](vi-Transforms) · [العربية](ar-Transforms) · [فارسی](fa-Transforms) · [ไทย](th-Transforms)

> 공통 스크린샷에는 영어 인터페이스가 표시됩니다.

# 변환

변환은 스케일링된 그리드의 형태를 변경합니다. 단순한 행이나 직사각형을 간격, 높이 변화, 오프셋 또는 아크가 있는 형태로 만드는 요소입니다.

![변환된 그리드 옆의 간격, 단차 및 엇갈림 값](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/transforms.png)

## 변환 조정 방법 선택

**K → 스케일링 → 배치**를 열어 Smart 패널에서 **간격(m)**, **단차(m)**, **엇갈림(m)** 및 **Z 엇갈림(m)**을 직접 입력하세요. 아래 **회전** 행을 사용하여 복사본별 각도와 X/Y 진행 선택자를 설정합니다. 플레이어 기준 조작이 활성화되어 있어도 패널은 그리드의 X/Y/Z 축을 유지합니다.

또는 아래 설명된 수정 키와 마우스 휠 또는 숫자 키패드를 사용하세요. 런타임 HUD는 조정 중에 활성 변환, 대상 축 및 값을 표시하며, 별도의 값 입력 패널이 아닙니다. **배치 즉시 적용**이 꺼져 있으면 패널의 배치 형상 편집은 **적용**을 기다립니다. 적용하면 미리보기가 업데이트되며, FICSIT 빌드 건을 발사하면 건설됩니다.

## 간격

간격은 각 복사본 사이에 추가 거리를 더합니다.

다음 용도로 사용하세요:

- 벨트 공간이 필요한 기계 행.
- 의도적인 간격이 있는 토대.
- 더 깔끔한 생산 레이아웃.

조작법:

- `;`을(를) 누른 상태에서
- `Num 8`, `Num 5` 또는 마우스 휠을 사용하세요.
- `Num 0`을(를) 눌러 X, Y 및 Z 간격을 전환하세요.

## 단차

단차는 각 행 또는 열을 올리거나 내립니다.

다음 용도로 사용하세요:

- 계단식 토대 레이아웃.
- 계단식 공장.
- 경사로 및 장식 구조물 작업.

조작법:

- `I`을(를) 누른 상태에서
- `Num 8`, `Num 5` 또는 마우스 휠을 사용하세요.
- `Num 0`을(를) 눌러 X 및 Y 단차 조정을 전환하세요.

## 엇갈림

엇갈림은 행 또는 레이어에 오프셋을 적용합니다.

다음 용도로 사용하세요:

- 대각선처럼 보이는 패턴.
- 기계 행을 오프셋합니다.
- 기울어지거나 경사진 다층 레이아웃.

조작법:

- `Y`을(를) 누릅니다.
- `Num 8`, `Num 5` 또는 마우스 휠을 사용합니다.
- `Num 0`을(를) 눌러 **Stack** 및 **Flat** 엇갈림 계열 간에 전환합니다. 같은 계열 내에서 방향을 전환하려면 `Y`을(를) 다시 누릅니다 (`Num 9` / `Num 3`은(는) Stack 또는 Flat으로 바로 이동합니다).

## 회전

회전은 수평 호를 따라 복사본을 배치합니다 — 각 복사본은 이전 복사본보다 조금 더 요(yaw) 회전합니다.

다음 용도로 사용하세요:

- 곡선형 벽.
- 원형 기초 패턴.
- 장식용 호.

조작법:

- `,`을(를) 누릅니다.
- `Num 8`, `Num 5` 또는 마우스 휠을 사용하여 복사본당 각도를 설정합니다.
- `Num 0`을(를) 누르거나 (Smart! 패널의 회전 행에 있는 **X/Y 선택기** 사용) 회전 축적을 위한 그리드 축을 선택합니다:
  - **X** (기본값) — 회전이 열을 따라 누적되므로, **경로**가 확장되면서 곡선을 이룹니다.
  - **Y** — 회전이 행을 따라 누적되므로, 대신 **행**이 수직 축을 중심으로 부채꼴로 퍼집니다.

그리드 회전은 수평 요(yaw) 호를 생성하며, 수직 아치 도구를 추가하지는 않습니다. 파이프라인/하이퍼튜브 벽 지지대의 **벽 회전**은 수직 경로를 포함하여 지지대 자체를 회전시키는 별도의 기본 45° 제어 기능입니다. 기본 기울어진 기둥도 반복 시 선택된 부모 프레임을 유지합니다.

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
