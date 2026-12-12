# PTManager

**2026 모바일프로그래밍 현장프로젝트 1팀**

소규모 매장의 직원과 사장이 근무표를 공유하고, 대타 요청부터 QR 출퇴근과 급여 확인까지 두 앱에서 처리합니다.

[프로젝트](#프로젝트) · [팀 구성](#팀-구성) · [전체 저장소](https://github.com/orgs/parttime-manager/repositories)

## 프로젝트

| 저장소 | 소개 | 바로가기 |
| --- | --- | --- |
| [Android](https://github.com/parttime-manager/android-app) | 직원 앱에서 근무와 급여를 확인하고 사장 앱에서 근무표와 대타를 관리합니다. | [시작하기](https://github.com/parttime-manager/android-app#시작하기) · [사용 방법](https://github.com/parttime-manager/android-app#사용-방법) |
| [Backend](https://github.com/parttime-manager/backend) | 근무표, 근태, 대타 신청과 매장 정보를 두 앱에 제공하는 REST API입니다. | [시작하기](https://github.com/parttime-manager/backend#시작하기) · [API 안내](https://github.com/parttime-manager/backend#사용-방법) |
| [프로젝트 문서](../README.md) | 요구사항과 설계, 검증 범위와 배포 절차를 정리했습니다. | [요구사항](../docs/features/01-requirements.md) · [설계](../docs/architecture/01-architecture.md) |

<details>
<summary>핵심 기능과 주요 화면</summary>

<p align="center">
  <img src="../assets/key-features.svg" width="100%" alt="PTManager 핵심 기능"/>
</p>

2026-11-11 수정본을 Pixel 3a / Android 15 에뮬레이터와 로컬 데모 데이터로 촬영했습니다(대타 요청·승인은 입력·상세 화면).

### 직원 · 출근과 대타 요청, 급여 확인

| 01. 오늘 근무·출근 | 02. 대타 요청 | 03. 근무·급여 통계 |
| :---: | :---: | :---: |
| <img src="../assets/captures/employee-home.png" width="240" alt="직원 오늘 근무·출근 화면"/> | <img src="../assets/captures/employee-swap-request.png" width="240" alt="직원 대타 요청 화면"/> | <img src="../assets/captures/employee-stats.png" width="240" alt="직원 근무·급여 통계 화면"/> |

### 사장 · 출근 인증과 근무 관리

| 01. 출근 QR | 02. 직원별 주간 스케줄 | 03. 대타 요청 승인 |
| :---: | :---: | :---: |
| <img src="../assets/captures/employer-attendance-qr.png" width="240" alt="사장 출근 QR 화면"/> | <img src="../assets/captures/employer-schedule.png" width="240" alt="사장 직원별 주간 스케줄 화면"/> | <img src="../assets/captures/employer-swap-approval.png" width="240" alt="사장 대타 요청 승인 화면"/> |

</details>

<details>
<summary>기술 스택과 시스템 아키텍처</summary>

<p align="center">
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin"/>
  <img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android"/>
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
</p>

<p align="center">
  <img src="../assets/architecture.svg" width="100%" alt="PTManager 시스템 아키텍처"/>
</p>

두 앱은 단일 REST API와 DB를 공유하며 `android-app/`의 `employee/`·`employer/`·`common/`으로 구성합니다. 서버가 역할·매장 소속을 검사하고 FCM·S3는 로컬에서 스텁을 씁니다. 백엔드(헥사고날)와 Android(MVVM·클린)의 경계는 [아키텍처 설계](../docs/architecture/01-architecture.md#아키텍처와-경계)를 따릅니다.

</details>

## 팀 구성

| 팀원 | 역할 | 담당 업무 |
| :---: | --- | --- |
| <a href="https://github.com/ken-jeong"><img src="https://github.com/ken-jeong.png?size=160" width="64" height="64" alt="정상겸"/></a><br/>[정상겸](https://github.com/ken-jeong) | 팀장 · 풀스택 | 양쪽 앱 화면/API 연동 전반 |
| <a href="https://github.com/Movinggun-bit"><img src="https://github.com/Movinggun-bit.png?size=160" width="64" height="64" alt="이동건"/></a><br/>[이동건](https://github.com/Movinggun-bit) | 풀스택 · 인프라 | 백엔드 코어 (인증·RBAC·REST API) · CI/CD |
| <a href="https://github.com/pinoba"><img src="https://github.com/pinoba.png?size=160" width="64" height="64" alt="김병수"/></a><br/>[김병수](https://github.com/pinoba) | 백엔드 · 문서 작성 | 회전형 QR · 공지 첨부파일 |
| <a href="https://github.com/dkflfkd-cmyk"><img src="https://github.com/dkflfkd-cmyk.png?size=160" width="64" height="64" alt="정윤아"/></a><br/>[정윤아](https://github.com/dkflfkd-cmyk) | 프론트엔드 | 직원용 앱 - 화면 디자인 · 인수인계 노트 |
| <a href="https://github.com/rlacodms24-afk"><img src="https://github.com/rlacodms24-afk.png?size=160" width="64" height="64" alt="김채은"/></a><br/>[김채은](https://github.com/rlacodms24-afk) | 프론트엔드 | 사장용 앱 - 화면 디자인 · 인수인계 노트 |
