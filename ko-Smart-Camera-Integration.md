[English](Smart-Camera-Integration) · [Deutsch](de-Smart-Camera-Integration) · [Español](es-Smart-Camera-Integration) · [Français](fr-Smart-Camera-Integration) · [Italiano](it-Smart-Camera-Integration) · [日本語](ja-Smart-Camera-Integration) · [한국어](ko-Smart-Camera-Integration) · [Polski](pl-Smart-Camera-Integration) · [Português (Brasil)](pt-BR-Smart-Camera-Integration) · [Русский](ru-Smart-Camera-Integration) · [Türkçe](tr-Smart-Camera-Integration) · [简体中文](zh-Hans-Smart-Camera-Integration) · [繁體中文](zh-Hant-Smart-Camera-Integration) · [Български](bg-Smart-Camera-Integration) · [Magyar](hu-Smart-Camera-Integration) · [Norsk](no-Smart-Camera-Integration) · [Українська](uk-Smart-Camera-Integration) · [Tiếng Việt](vi-Smart-Camera-Integration) · [العربية](ar-Smart-Camera-Integration) · [فارسی](fa-Smart-Camera-Integration) · [ไทย](th-Smart-Camera-Integration)

# Smart Camera 2.0 연동 모드 통합

> 미출시 문서. 다음 호환 Smart! 릴리스와 함께 게시하세요. 이 후보 버전은 SMR의 현재 Smart! 패키지와 페어링할 수 없습니다.

Smart Camera는 독립적인 로컬 플레이어 뷰 서비스입니다. 모드는 친숙한 이름과 안정적인 네임스페이스 문자열 뷰 ID를 등록한 후, 세계 프레임 또는 절대 카메라 포즈를 제공합니다. 등록은 렌더링 및 저장된 플레이어 재정의와 분리됩니다. 유휴 상태의 뷰는 계속 검색 가능해야 하며, 대상이 준비될 때까지 비활성화하고 소유자/세계 종료 시 등록을 해제하세요.

[전체 API 가이드](https://github.com/majormer/SmartCamera/blob/master/SMARTCAMERA_API_INTEGRATION.md)에서는 선택적 플러그인/모듈 종속성, 기능 검색, 코드 예제, 소유권, 다중 뷰, 설정 범위, 저장 범위, 수명 주기 및 마이그레이션을 다룹니다. [완전한 우주 엘리베이터 카메라 플러그인](https://github.com/majormer/SmartCamera/tree/master/docs/examples/SpaceElevatorCamera)은 자체 player-look 제어 기능을 갖추고 SmartFoundations 종속성이 없는 테스트된 소스 참조로 포함되어 있습니다.

플레이어 대상 동작 및 스크린샷: [Smart Camera](ko-Smart-Camera).

_마지막 업데이트: 2026-10-13 · Smart Camera 2.0.0 (미출시)_
