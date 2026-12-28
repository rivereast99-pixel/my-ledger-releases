# 가계부Pro (My Ledger Pro) 공식 배포 저장소

이 저장소는 **가계부Pro** 설치 파일(`.exe` · `.ipa` · `.apk`) 전용 공식 배포 페이지입니다.

## 최신 버전 다운로드
[최신 릴리스 페이지 열기 (v1.10.3)](https://github.com/rivereast99-pixel/my-ledger-releases/releases/latest)

| 플랫폼 | 최신 버전 | 설치 파일 |
| --- | --- | --- |
| Windows PC | `v1.10.3` | `MyLedgerPro-Setup-1.10.3.exe` |
| iPhone (iOS) | `v1.10.3` | `MyLedgerPro.ipa` |
| Galaxy (Android) | `v1.8.2` | `MyLedgerPro.apk` |
| 무결성 체크섬 | - | `SHA256SUMS.txt` |

## 주요 기능 및 최신 업데이트 (2026-12-28)
- **PC 자동 업데이트 버전 오감지 버그 수정 (PC v1.10.3)**: iOS·Android 단독 패치로 GitHub 릴리스 태그가 올라갈 때 PC에 불필요한 업데이트 알림이 반복되던 문제를 실제 `.exe` 설치 파일명 버전 기준으로 비교하도록 수정했습니다.
- **iOS 홈 화면 위젯 빈 화면 버그 수정 (iOS v1.10.3)**: iLoader·Sideloadly·SideStore 등 어떤 설치 도구로 설치해도 실제 서명된 App Group(`embedded.mobileprovision`)을 자동 감지하고 Keychain 공유 백업을 적용해 위젯 내역과 금액이 즉시 표시됩니다.
- **시스템 자동 테마(라이트/다크) 전 플랫폼 완전 연동**: PC·아이폰·갤럭시 모두 시스템이 다크 모드에서 라이트 모드로 바뀔 때 즉시 자동 전환됩니다.
- **카카오지도 2D 소비 지도 · 현재 위치 우선 표시**: 현황 탭 미리보기와 전체 소비 지도 모두 사용자 현재 위치(GPS) 우선 표시 및 지출 위치 중심 자동 정렬을 지원합니다.
- **초대 코드 최초 1회 인증**: 개발자에게 발급받은 초대 코드를 처음 1회만 입력하면 이후 자동 업데이트 시 재입력 없이 이용할 수 있습니다.
- **동기화 끄기 · 연결 끊기 (기기 독립 분리)**: 다른 기기 원본 데이터는 유지한 채 현재 기기만 로컬 단독 전환하거나 새 독립 장부로 분리할 수 있으며, 빈 가계부로 새로 시작 시 2차 최종 확인 + 사용자 책임 고지가 적용됩니다.
- **종단간 암호화(E2EE · AES-256-GCM + RSA-OAEP-256)**: 거래 내역·자산·메모·위치 데이터는 사용자 기기에서만 암·복호화되어 개발자와 서버도 열람할 수 없습니다.

## iOS AltStore / SideStore 공식 소스 주소
```text
https://raw.githubusercontent.com/rivereast99-pixel/my-ledger-releases/main/altstore-source.json
```
