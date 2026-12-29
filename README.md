# 가계부Pro (My Ledger Pro) 공식 배포 저장소

이 저장소는 **가계부Pro** 설치 파일(`.exe` · `.ipa` · `.apk`) 전용 공식 배포 페이지입니다.

## 최신 버전 다운로드
[최신 릴리스 페이지 열기 (v1.10.4)](https://github.com/rivereast99-pixel/my-ledger-releases/releases/latest)

| 플랫폼 | 최신 버전 | 설치 파일 |
| --- | --- | --- |
| Windows PC | `v1.10.4` | `MyLedgerPro-Setup-1.10.4.exe` |
| iPhone (iOS) | `v1.10.3` | `MyLedgerPro.ipa` |
| Galaxy (Android) | `v1.8.3` | `MyLedgerPro.apk` |
| 무결성 체크섬 | - | `SHA256SUMS.txt` |

## 주요 기능 및 최신 업데이트 (2026-12-28)
- **PC GPS 현재 위치 인식 버그 완전 수정 (PC v1.10.4)**: Windows 기본 위치 서비스(`GeoCoordinateWatcher` + WinRT `Geolocator`)를 Electron 네이티브 IPC로 직접 연동해 PC에서도 소비 지도·위치 선택 시 현재 위치가 즉시 인식됩니다.
- **PC 자동 업데이트 버전 오감지 버그 수정 (PC v1.10.3+)**: 실제 `.exe` 설치 파일명 버전 기준으로 비교해 iOS·Android 단독 패치 시 PC에 불필요한 업데이트 알림이 뜨지 않습니다.
- **iOS 홈 화면 위젯 빈 화면 버그 수정 (iOS v1.10.3)**: iLoader·Sideloadly·SideStore 등 어떤 설치 도구로 설치해도 실제 서명된 App Group(`embedded.mobileprovision`)을 자동 감지하고 Keychain 공유 백업을 적용해 위젯 내역과 금액이 즉시 표시됩니다.
- **시스템 자동 테마(라이트/다크) 전 플랫폼 완전 연동**: PC·아이폰·갤럭시 모두 시스템이 다크 모드에서 라이트 모드로 바뀔 때 즉시 자동 전환됩니다.
- **카카오지도 2D 소비 지도 · 현재 위치 우선 표시**: 현황 탭 미리보기와 전체 소비 지도 모두 사용자 현재 위치(GPS) 우선 표시 및 지출 위치 중심 자동 정렬을 지원합니다.
- **초대 코드 최초 1회 인증 · 동기화 연결 끊기 · 종단간 암호화(E2EE)**: 모든 거래 내역·자산·메모·위치 데이터는 사용자 기기에서만 암·복호화됩니다.

## iOS AltStore / SideStore 공식 소스 주소
```text
https://raw.githubusercontent.com/rivereast99-pixel/my-ledger-releases/main/altstore-source.json
```
