# PTManager

**소규모 사업장의 인력 운영 효율화를 위한 데이터 기반 근무 관리 및 의사결정 지원 시스템 개발**

PTManager — Data-Driven Workforce Management and Decision Support System for Small Businesses

직원이 제출한 근무 가능 시간과 시간대별 매출을 활용해 사장이 부족한 인력을 확인하고 편성 비용을 비교합니다. [산학협력 실증 계획과 예제](https://github.com/parttime-manager/parttime-manager/blob/main/docs/industry/field-validation.md)

**2026 모바일프로그래밍 현장프로젝트 1팀**

소규모 매장의 직원과 사장이 근무표를 공유하고, 대타 요청부터 QR 출퇴근과 급여 확인까지 두 앱에서 처리합니다.

[프로젝트 저장소](https://github.com/parttime-manager/parttime-manager) · [시작하기](https://github.com/parttime-manager/parttime-manager#시작하기) · [문서 목차](https://github.com/parttime-manager/parttime-manager/blob/main/docs/README.md) · [팀 구성](#팀-구성)

## 프로젝트

Android 앱과 백엔드, 프로젝트 문서를 [parttime-manager/parttime-manager](https://github.com/parttime-manager/parttime-manager)에서 함께 관리합니다.

| 구성 | 주요 내용 | 바로가기 |
| --- | --- | --- |
| [Android 앱](https://github.com/parttime-manager/parttime-manager/tree/main/android-app) | 직원은 근무 일정과 급여를 확인하고 사장은 근무표와 대타 요청을 관리합니다. | [빌드와 실행](https://github.com/parttime-manager/parttime-manager/blob/main/android-app/README.md#시작하기) · [사용 방법](https://github.com/parttime-manager/parttime-manager/blob/main/android-app/README.md#사용-방법) |
| [백엔드](https://github.com/parttime-manager/parttime-manager/tree/main/backend) | 근무표와 근태를 기록하고 대타 신청과 매장 정보를 관리합니다. | [서버 실행](https://github.com/parttime-manager/parttime-manager/blob/main/backend/README.md#시작하기) · [API 계약](https://github.com/parttime-manager/parttime-manager/blob/main/docs/api/README.md) |
| [프로젝트 문서](https://github.com/parttime-manager/parttime-manager/blob/main/docs/README.md) | 요구사항과 설계, 검증 범위와 배포 절차를 정리했습니다. | [요구사항](https://github.com/parttime-manager/parttime-manager/blob/main/docs/features/requirements.md) · [설계](https://github.com/parttime-manager/parttime-manager/blob/main/docs/architecture/overview.md) |

<details>
<summary>주요 화면</summary>

2026-11-11 수정본을 Pixel 3a / Android 15 에뮬레이터와 로컬 데모 데이터로 촬영했습니다(대타 요청·승인은 입력·상세 화면).

### 직원 · 출근과 대타 요청, 급여 확인

| 01. 오늘 근무·출근 | 02. 대타 요청 | 03. 근무·급여 통계 |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/parttime-manager/parttime-manager/main/assets/captures/employee-home.png" width="240" alt="직원 오늘 근무·출근 화면"/> | <img src="https://raw.githubusercontent.com/parttime-manager/parttime-manager/main/assets/captures/employee-swap-request.png" width="240" alt="직원 대타 요청 화면"/> | <img src="https://raw.githubusercontent.com/parttime-manager/parttime-manager/main/assets/captures/employee-stats.png" width="240" alt="직원 근무·급여 통계 화면"/> |

### 사장 · 출근 인증과 근무 관리

| 01. 출근 QR | 02. 직원별 주간 스케줄 | 03. 대타 요청 승인 |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/parttime-manager/parttime-manager/main/assets/captures/employer-attendance-qr.png" width="240" alt="사장 출근 QR 화면"/> | <img src="https://raw.githubusercontent.com/parttime-manager/parttime-manager/main/assets/captures/employer-schedule.png" width="240" alt="사장 직원별 주간 스케줄 화면"/> | <img src="https://raw.githubusercontent.com/parttime-manager/parttime-manager/main/assets/captures/employer-swap-approval.png" width="240" alt="사장 대타 요청 승인 화면"/> |

</details>

## 팀 구성

| 팀원 | 역할 | 담당 업무 |
| :---: | --- | --- |
| <a href="https://github.com/ken-jeong"><img src="https://github.com/ken-jeong.png?size=160" width="64" height="64" alt="정상겸"/></a><br/>[정상겸](https://github.com/ken-jeong) | 팀장 · 풀스택 | 양쪽 앱 화면/API 연동 전반 |
| <a href="https://github.com/Movinggun-bit"><img src="https://github.com/Movinggun-bit.png?size=160" width="64" height="64" alt="이동건"/></a><br/>[이동건](https://github.com/Movinggun-bit) | 풀스택 · 인프라 | 백엔드 코어 (인증·RBAC·REST API) · CI/CD |
| <a href="https://github.com/pinoba"><img src="https://github.com/pinoba.png?size=160" width="64" height="64" alt="김병수"/></a><br/>[김병수](https://github.com/pinoba) | 백엔드 · 문서 작성 | 회전형 QR · 공지 첨부파일 |
| <a href="https://github.com/dkflfkd-cmyk"><img src="https://github.com/dkflfkd-cmyk.png?size=160" width="64" height="64" alt="정윤아"/></a><br/>[정윤아](https://github.com/dkflfkd-cmyk) | 프론트엔드 | 직원용 앱 - 화면 디자인 · 인수인계 노트 |
| <a href="https://github.com/rlacodms24-afk"><img src="https://github.com/rlacodms24-afk.png?size=160" width="64" height="64" alt="김채은"/></a><br/>[김채은](https://github.com/rlacodms24-afk) | 프론트엔드 | 사장용 앱 - 화면 디자인 · 인수인계 노트 |
