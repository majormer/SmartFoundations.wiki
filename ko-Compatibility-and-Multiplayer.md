[English](Compatibility-and-Multiplayer) · [Deutsch](de-Compatibility-and-Multiplayer) · [Español](es-Compatibility-and-Multiplayer) · [Français](fr-Compatibility-and-Multiplayer) · [Italiano](it-Compatibility-and-Multiplayer) · [日本語](ja-Compatibility-and-Multiplayer) · [한국어](ko-Compatibility-and-Multiplayer) · [Polski](pl-Compatibility-and-Multiplayer) · [Português (Brasil)](pt-BR-Compatibility-and-Multiplayer) · [Русский](ru-Compatibility-and-Multiplayer) · [Türkçe](tr-Compatibility-and-Multiplayer) · [简体中文](zh-Hans-Compatibility-and-Multiplayer) · [繁體中文](zh-Hant-Compatibility-and-Multiplayer) · [Български](bg-Compatibility-and-Multiplayer) · [Magyar](hu-Compatibility-and-Multiplayer) · [Norsk](no-Compatibility-and-Multiplayer) · [Українська](uk-Compatibility-and-Multiplayer) · [Tiếng Việt](vi-Compatibility-and-Multiplayer) · [العربية](ar-Compatibility-and-Multiplayer) · [فارسی](fa-Compatibility-and-Multiplayer) · [ไทย](th-Compatibility-and-Multiplayer)

# 호환성 및 멀티플레이어

Smart!는 저장 파일 친화적으로 설계되었습니다. 일반적인 새티스팩토리 건물을 배치하고 일반적인 재료 비용을 청구합니다.

## 지원되는 게임 버전

Smart! 35.0.0은 **새티스팩토리 1.2.4 / CL 502094 이상** 및 **SML 3.12.x**를 대상으로 합니다. 설치 전에 게임 및 모드 로더를 업데이트하세요. 이전 게임 빌드는 지원되지 않습니다.

둘 다 설치된 경우 Smart Camera 2.0과 Smart! 35.0은 호환되는 쌍으로 함께 업데이트해야 합니다. 카메라는 단독으로도 작동하며, Smart의 건물 도구는 카메라를 필요로 하지 않습니다. 카메라 설정 및 HUD 외관은 서버의 모든 사용자가 아닌 각 로컬 플레이어에게 속합니다.

## 저장 안전성

Smart!를 제거하면, 이 모드가 배치한 건물들은 일반적인 새티스팩토리 건물로 남아야 합니다. Smart!의 편의 도구는 잃게 되지만, 공장은 여전히 불러올 수 있어야 합니다.

## 기타 모드

Smart!는 다음 모드와 가장 잘 작동합니다:

- 기본 게임 건물.
- 일반적인 새티스팩토리 건물처럼 작동하는 모드 건물.
- 표준 배치 및 홀로그램 동작.

일부 모드 또는 특수한 건물은 Smart!가 해당 건물에 대한 명시적 지원을 추가할 때까지 올바르게 스케일링되지 않을 수 있습니다.

## 멀티플레이어

Smart!는 전용 서버의 멀티플레이어 환경에서 작동합니다. Smart!의 모든 기능 — 그리드 스케일링, 자동 연결(벨트, 파이프, 전력), Smart 청사진, 확장, Smart 업그레이드, Smart 복원, Smart 해체 — 는 클라이언트로 플레이할 때도 정상적인 건설 비용으로 작동합니다. Smart!가 배치하는 모든 것은 표준이고 완전히 복제된 게임 건물입니다. 다른 플레이어는 이를 볼 수 있고, 사용하며, 해체할 수 있으며, 마치 직접 건설한 것과 동일합니다.

- **전용 서버:** Windows와 Linux 모두 지원됩니다.
- **Smart 청사진 크기 상한:** 서버에서 단일 청사진 그리드 배치는 제한이 있습니다(대략 건물 수천 개 또는 연결된 벨트/파이프 수백 개 중 먼저 도달하는 값). 이를 초과하면 Smart!가 배치를 거부합니다 — HUD에서 더 작은 섹션으로 건설하라고 알려주며, 그리드는 계속 활성화되어 배치할 수 있습니다. 안전한 건설 페이로드 제한은 싱글플레이어 및 리스닝 서버 세션에도 적용됩니다. [Smart 어시스턴스](ko-Smart-Assistance)를 비활성화하고 레시피를 다시 선택하면 대형 바닐라 청사진을 정상적으로 배치할 수 있습니다.
- **대형 그리드는 점진적으로 건설됩니다:** 매우 큰 스케일링된 건설을 확정하면 몇 순간 동안 백그라운드에서 건설되므로 서버가 응답 상태를 유지하고 건설 중 아무도 연결이 끊기지 않습니다.
- **서버 관리자용:** 서버와 모든 클라이언트에 동일한 Smart! 버전을 설치하세요. 모드를 업데이트할 때 모드 매니저가 이를 일치 상태로 유지합니다.
- **Smart Camera**(동반 모드)도 멀티플레이어에서 작동합니다.

멀티플레이어는 싱글플레이어보다 최신 기능이므로, 멀티플레이어 세션에서 싱글플레이어와 다르게 작동하는 부분이 있다면 버그입니다 — GitHub나 Discord에 신고해 주시고, 무엇을 건설 중이었는지, 호스트였는지 클라이언트였는지 언급해 주세요.

각 플레이어의 세션 어시스턴스 토글은 자신의 건설 도구에만 영향을 미칩니다. 원격 확장/복원은 리스닝 서버 호스트의 미리보기 및 설정을 클라이언트의 작업과 분리하여 유지합니다.

## 조사 중인 알려진 보고 사항

- 간헐적인 비/해체 충돌 ([#514](https://github.com/majormer/SmartFoundations/issues/514)); 보호 조치가 개선되었지만 근본 원인은 해결되지 않았습니다.
타사 건물 간격 프로필은 일반적으로 유지 관리되지 않습니다. 호환되는 수동 간격은 우회책일 뿐, 다른 모드의 전체 건물 세트에 대한 지원을 보장하지는 않습니다.

이러한 문제를 신고할 때 게임/Smart!/SML 버전, 호스트인지 클라이언트인지, 레이아웃 및 설정, 설치된 다른 모드, 그리고 가능한 경우 해당 동작을 재현하는 세이브 파일이나 청사진을 포함하세요.

## 청사진 설계소

지원되는 네이티브 배치는 청사진 저장 시 캡처되도록 설계자 소유권을 유지합니다. Smart는 네이티브 설계자 제한을 제거하지 않습니다: 바닐라에서 해당 건물에 유효하지 않은 경우 Smart를 통해 유효해지지 않습니다. 적용 가능한 워크플로우는 [지원되는 건물](ko-Supported-Buildings)을 참조하세요.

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
