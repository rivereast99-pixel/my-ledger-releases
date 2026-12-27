# 가계부Pro (My Ledger Pro) 공식 배포 저장소

이 저장소는 **가계부Pro** 설치 파일(`.exe` · `.ipa` · `.apk`) 전용 공식 배포 페이지입니다.

## 최신 버전 다운로드
[최신 릴리스 페이지 열기 (v1.10.1)](https://github.com/rivereast99-pixel/my-ledger-releases/releases/latest)

| 플랫폼 | 최신 앱 버전 | 설치 파일 버전 | 설치 파일 |
| --- | --- | --- | --- |
| Windows PC | `v1.10.1` | `v1.10.1` | `MyLedgerPro-Setup-1.10.1.exe` |
| iPhone (iOS) | `v1.10.1` | `v1.7.12` | `MyLedgerPro.ipa` |
| Galaxy (Android) | `v1.8.1` | `v1.5.9` | `MyLedgerPro.apk` |
| 무결성 체크섬 | - | - | `SHA256SUMS.txt` |

## 주요 기능 및 최신 업데이트 (2026-12-27)
- **PC 설치 버전 `v1.10.1` 통일**: Windows 설치 프로그램과 앱 기능 버전이 `v1.10.1`로 일치하며, 실행 시 새 버전 자동 감지·SHA-256 무결성 검증 후 안전하게 재설치됩니다.
- **초대 코드 최초 1회 인증**: 개발자에게 발급받은 초대 코드를 처음 1회만 입력하면 이후 자동 업데이트 시 재입력 없이 이용할 수 있습니다.
- **동기화 끄기 · 연결 끊기 (기기 독립 분리)**: 다른 기기 원본 데이터는 그대로 유지한 채 현재 기기만 로컬 단독 전환하거나 새 독립 장부로 분리할 수 있으며, 빈 장부로 새로 시작 시 2차 최종 확인 + 사용자 책임 고지가 적용됩니다.
- **카카오지도 2D 소비 지도 및 장소 검색**: 현황 탭 전국 소비 지도 미리보기, 도넛 차트·열화상 히트맵·행정구역별 분석, 공식 지도/스카이뷰·확대/축소 컨트롤, 현재 위치 우선 이동 및 초성/1글자 실시간 검색을 지원합니다.
- **종단간 암호화(E2EE · AES-256-GCM + RSA-OAEP-256)**: 거래 내역·자산·메모·위치 데이터는 사용자 기기에서만 암·복호화되어 개발자와 서버도 열람할 수 없습니다.

## iOS AltStore / SideStore 공식 소스 주소
```text
https://raw.githubusercontent.com/rivereast99-pixel/my-ledger-releases/main/altstore-source.json
```
