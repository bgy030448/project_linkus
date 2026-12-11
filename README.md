<div align="center">

<img src="docs/images/readme-banner.svg" alt="LinkUs - 지도 위에서 주변 이야기를 찾고, 그 자리에서 대화합니다" width="100%">

현재 위치를 기준으로 <b>지도 위의 게시물</b>과 <b>반경 5km의 최근 대화</b>를 보고,<br>
같은 장소에서 바로 글을 남기고 이야기하는 위치 기반 커뮤니티 웹 서비스

[![시연 영상](https://img.shields.io/badge/시연_영상-YouTube-3b7fb6?style=for-the-badge)](https://youtu.be/drpw6AdxIxw)
[![원본 레포](https://img.shields.io/badge/원본_레포-JephyrWing/project__linkus-555555?style=for-the-badge)](https://github.com/JephyrWing/project_linkus)
[![로컬 실행](https://img.shields.io/badge/로컬_실행-docs-555555?style=for-the-badge)](docs/local-setup.md)

| 기간 | 인원 | 내 역할 | 작업 기록 |
|:---:|:---:|:---:|:---:|
| 2026.06.08 – 07.02 · 4주 | 5인 (Front 2 · Back 2 · Lead 1) | **Frontend · 기획 · QA** | 커밋 78 · PR 78 · WBS 35건 |

[👤 내가 맡은 일](#me) · [🎬 시연](#demo) · [01 개요](#overview) · [02 시스템](#system) · [03 구현](#impl) · [04 검증](#qa) · [05 회고](#retro) · [👥 팀](#team)

</div>

> 팀 프로젝트 원본을 포크한 저장소입니다. 서비스 전체를 함께 설명하고, **내가 맡은 부분은 ✅로 표시**했습니다.

<br>

<a name="me"></a>
<h2 align="center">👤 내가 맡은 일</h2>

<p align="center">
  <img src="docs/images/readme-myrole.png" alt="내가 맡은 일: 커밋 78개, 머지된 PR 78건, WBS 담당 업무 35건, 추가한 코드 16,060줄, 세 가지 역할과 화면별 코드 기여 비율" width="100%">
</p>

<p align="center"><b>요구사항·화면 정책</b>을 정리하고, 서비스의 중심인 <b>지도 게시물·로드뷰</b>를 맡아 구현했으며, <b>통합 QA</b>로 화면과 API 결과를 맞췄습니다.</p>

<p align="center">
  <img src="docs/images/readme-mytimeline.png" alt="내 작업 흐름: 화면 골격(28) → 화면 분리(8) → 게시물·로드뷰(22) → 모달·꾸미기(15) → 마무리(5)" width="100%">
</p>

<details>
<summary><b>담당 업무 상세 보기</b></summary>

<br>

> 커밋·PR·코드 줄 수는 원본 저장소의 Git 기록(2026.06.10 – 07.02, 머지 커밋 제외), WBS 건수는 원본 WBS 기준이다.

#### 기획 · 화면 정책
- 요구사항 59건(P0 34 · P1 13 · P2 12)을 화면 경로(Route), API·데이터, 정상·오류 상태, QA 항목과 연결한 **기능 정책 문서**로 정리했다.
- 비회원 · 회원 · 관리자별로 볼 수 있는 화면과 할 수 있는 행동을 나누고, 지도·채팅의 이용 흐름을 정리했다. 신고·관리자 정책 검토에도 참여했다.
- 문서와 코드를 대조하다가 `/mappost`가 위치 채팅 지도, `/roadpost`가 게시물·로드뷰를 맡는다는 점을 확인하고, 팀원이 경로 이름만 보고 기능을 다르게 이해하지 않도록 문서 표현을 실제 구현에 맞췄다.

#### 프론트엔드 구현 ✅
| 영역 | 구현 내용 |
|---|---|
| 지도 게시물 | 보고 있는 지도 영역(남서·북동 좌표)의 게시물 조회, 커스텀 마커, 좋아요, 파란 작성 마커로 글쓰기, 작성자만 수정 |
| 로드뷰 | 마커를 꾹 누르면 로드뷰 열기, 로드뷰 안에서 마커 찍기·고도 조절 슬라이더, 탐험 모드 UI |
| 게시물 카드·모달 | 지도와 로드뷰가 함께 쓰는 공통 카드(`PostOverlayCard`), 드래그·크기 조절 모달, 사진 교체, 긴 글·아이디 말줄임 |
| 꾸미기 | 마커 형태·색상(사용자 지정 색 포함)을 `"형태_색상"`으로 저장, 게시물·채팅 창과 툴팁에 사용자 색 반영 |
| 내비게이션 | Post·Chat 전환 버튼과 화면별 노출, 로그인 상태별 사이드바·프로필, 라우팅 구조 |
| 실시간 채팅 화면 | 채팅을 지도(`MapChat`)·목록(`ChatList`)으로 분리, 내 채팅 오른쪽 정렬, 지도 위 채팅 더보기/접기 |
| 온보딩·안내 | 스플래시 애니메이션, 첫 방문·수동 실행 튜토리얼(회원 11단계 · 비회원 9단계), 모바일 반응형, 하단 안내 페이지 5종 |
| 회원 흐름 보완 | 마이페이지 '지도 보기'로 해당 마커 이동, 회원가입 순서 강제, 비로그인 작성 시 로그인 안내, 정보 수정 후 홈 이동 |
| 초기 화면 틀 | 관리자·신고 페이지의 초기 골격 (이후 김수현님이 API 연결·고도화) |

#### 백엔드 보완 ✅
- 게시물 수정 API를 `multipart/form-data`로 바꿔 **글과 사진을 함께 수정**할 수 있게 했다(새 사진은 S3 업로드, 없으면 기존 사진 유지).
- 로드뷰에서 정한 **고도(altitude)** 를 게시물에 저장하도록 수정 요청 DTO와 서비스를 보완했다.

#### 통합 QA
- 통합 QA에서 화면 동작과 API 처리 결과가 일치하는지 점검했다(WBS 검증 업무 6건).
- 이후 프로젝트 기록을 다시 검토하며 기능 8개 기준의 인수 기준(AC) 8개와 테스트 케이스(TC) 21개를 작성했다(미실행).

</details>

<br>

<a name="demo"></a>
<h2 align="center">🎬 시연 영상</h2>

<p align="center">
  <a href="https://youtu.be/drpw6AdxIxw"><img src="https://img.youtube.com/vi/drpw6AdxIxw/hqdefault.jpg" alt="LinkUs 시연 영상" width="70%"></a>
</p>

<div align="center">

| [0:25](https://youtu.be/drpw6AdxIxw?t=25) | [1:00](https://youtu.be/drpw6AdxIxw?t=60) | [1:25](https://youtu.be/drpw6AdxIxw?t=85) | [3:06](https://youtu.be/drpw6AdxIxw?t=186) | [4:08](https://youtu.be/drpw6AdxIxw?t=248) | [5:02](https://youtu.be/drpw6AdxIxw?t=302) | [7:36](https://youtu.be/drpw6AdxIxw?t=456) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 튜토리얼 ✅ | 비로그인 채팅 | 가입·로그인 | 게시글 남기기 ✅ | 로드뷰 탐험 ✅ | 마이페이지 | 관리자 |

</div>

<br>

<a name="overview"></a>
<h2 align="center">01 · 프로젝트 개요</h2>

<p align="center">
  <img src="docs/images/readme-principles.png" alt="기획 배경과 설계 원칙: 장소에서 탐색을 시작, 목적에 따라 화면 분리, 가볍게 참여·안전하게 운영" width="100%">
</p>

<p align="center">
  <img src="docs/images/readme-results.png" alt="핵심 성과: 요구사항 59건, WBS 업무 98건, 위치 채팅 반경 5km·유지 60초, REST API 48개" width="100%">
</p>

<details>
<summary><b>기존 피드형 SNS와 비교 보기</b></summary>

<br>

| 구분 | 피드형 SNS | LinkUs |
|---|---|---|
| 기본 화면 | 시간순 피드 | **지도** |
| 장소 정보 | 게시물의 부가 정보 | 게시물·채팅의 **위치가 탐색 기준** |
| 실시간 소통 | 댓글·별도 메신저 | 지도 위 **위치 채팅** |
| 비회원 | 열람 제한 | **둘러보기 허용**, 작성 시점에 로그인 |
| 안전 장치 | 신고 중심 | 신고 + 금칙어 필터 + 회원 정지 + 재가입 방지 |

> 기대 효과는 검증할 가설이며, 활성 사용자·전환율 같은 사용자 지표는 측정하지 않았다.

</details>

<br>

<a name="system"></a>
<h2 align="center">02 · 시스템 개요</h2>

<p align="center">
  <img src="docs/images/readme-stack.png" alt="기술 스택: React 19, Kakao Maps SDK, Spring Boot 3.5, MySQL(RDS), Redis GEO, Amazon S3, Docker, GitHub Actions, AWS EC2 및 요청 흐름" width="100%">
</p>

<div align="center">

| 사용자 | 할 수 있는 일 |
|---|---|
| 비회원 | 지도·게시물 목록·위치 채팅 보기, 채팅 보내기 |
| 회원 | + 게시물 작성·좋아요·신고, 마이페이지, 꾸미기 |
| 관리자 (`ROLE_ADMIN`) | + 회원·게시물·채팅·신고·금칙어·정지 관리 |
| 정지 회원 | 보기만 가능, 게시물 작성 시 사유와 함께 경고 |

</div>

<details>
<summary><b>API · DB 구조 보기</b></summary>

<br>

| 도메인 | Base Path | 주요 기능 | 담당 |
|---|---|---|---|
| 회원 | `/api/users` | 가입·아이디/이메일 확인·카카오·구글 로그인·내 정보 | 팀 |
| 게시물 | `/api/posts` | 업로드·주변 조회·상세·**수정(사진·고도)**·삭제·좋아요 | 팀 · ✅ 수정 API |
| 채팅 | `/api/chats` | 작성·반경 5km 조회·작성자 정보 | 팀 |
| 신고 | `/api/reports` | 작성·삭제·내 신고 | 팀 |
| 관리자 | `/api/admin` | 회원·게시물·채팅·신고 조회와 삭제·처리 | 팀 |
| 정지 · 금칙어 | `/api/admin/bans` · `/api/admin/filters` | 정지·해제 · 금칙어 추가·삭제 | 팀 |

```mermaid
erDiagram
    users ||--o{ posts : writes
    users ||--o{ chats : sends
    users ||--o{ post_likes : likes
    posts ||--o{ post_likes : has
    users ||--o{ reports : reports
    posts ||--o{ reports : reported
    chats ||--o{ reports : reported
    users ||--o{ bans : banned
    posts {
        POINT location
        int altitude
        string marker_custom
        string box_custom
    }
    chats {
        POINT location
        string ip
    }
```

- 게시물·채팅 위치는 MySQL `POINT`(Hibernate Spatial)로 저장하고, 최근 채팅은 Redis GEO에서 반경 5km·60초 기준으로 조회한다.
- 사진은 Amazon S3에, 마커·게시물 꾸미기 값은 `marker_custom`·`box_custom`에 저장한다.

</details>

<br>

<a name="impl"></a>
<h2 align="center">03 · 서비스 구현</h2>

<p align="center">
  <img src="docs/images/readme-features-mine.png" alt="핵심 기능 6가지와 담당 표시: 지도 게시물·로드뷰·꾸미기·내비게이션은 내 담당, 위치 채팅은 화면 참여, 회원·신고·관리자는 팀" width="100%">
</p>

<details>
<summary><b>핵심 기능 흐름 보기</b></summary>

<br>

#### ① 지도 게시물 ✅

| 순서 | 처리 |
|:---:|---|
| 1 | 지도를 움직이면 보고 있는 영역의 남서·북동 좌표로 그 안의 게시물만 조회 |
| 2 | 커스텀 마커 클릭 → 간단 카드 → 상세 모달(본문·사진·좋아요) |
| 3 | 작성자는 수정·삭제, 다른 사용자는 좋아요·신고, 비로그인은 보기만 |
| 4 | 파란 작성 마커로 위치를 정하고 글·사진·마커 꾸미기를 저장 → 마커 갱신 |

#### ② 로드뷰 ✅

| 순서 | 처리 |
|:---:|---|
| 1 | 아무 마커나 꾹 누르면 그 위치의 로드뷰 열기 |
| 2 | 로드뷰 안에서 지도에서 찍은 위치에 마커를 세우고 고도만 조절 |
| 3 | 로드뷰 위 마커에서 게시물 카드를 열고, 지도와 같은 카드·모달로 상세 확인 |

#### ③ 위치 채팅 (✅ 화면)

| 순서 | 처리 |
|:---:|---|
| 1 | 채팅 지도에서 현재 위치 확인, 반경 5km·1분 이내 대화를 말풍선과 목록으로 표시 |
| 2 | 메시지 전송 → 금칙어 검사 → MySQL 저장 → Redis GEO 등록 → 목록 갱신 |
| 3 | 내 채팅은 오른쪽, 다른 사람 채팅은 왼쪽 · 지도 말풍선은 더보기/접기 |

</details>

<br>

<a name="qa"></a>
<h2 align="center">04 · 검증</h2>

<div align="center">

| 이용 과정 | 설계 기준 | 다음에 확인할 것 |
|---|---|---|
| 주변 게시물 탐색 | 지도와 게시물을 오가도 위치를 이해할 수 있어야 함 | 마커 선택부터 상세 확인까지의 과업 성공률 |
| 위치 채팅 전송 | 전송 결과와 오류 여부를 알 수 있어야 함 | 전송 성공률과 실패 후 재시도 |
| 로그인 | 회원 권한이 필요한 시점을 안내해야 함 | 로그인 후 하던 화면으로 복귀 |
| 신고·운영 | 신고 대상 확인과 조치가 이어져야 함 | 신고 접수부터 조치까지 걸리는 시간 |

</div>

- **통합 QA:** 화면 동작과 API 처리 결과가 일치하는지 점검했고, 과거 프론트엔드 빌드는 통과 기록이 있다.
- **후속 검증 기준:** 기능 8개에 대한 인수 기준 8개와 테스트 케이스 21개를 작성했다. 아직 실행하지 않았다.
- **한계:** 자동화 테스트 코드와 사용자 지표 측정은 없다. CI/CD에도 테스트 단계가 없어 후속 과제로 남겼다.

<br>

<a name="retro"></a>
<h2 align="center">05 · 발전 방향과 회고</h2>

<details open>
<summary><b>트러블슈팅</b></summary>

<br>

#### ① 지도·로드뷰 모드와 글쓰기 상태가 충돌

| 구분 | 내용 |
|---|---|
| 문제 | 지도·로드뷰 모드와 게시물 작성 상태가 서로 충돌했고, 지도와 로드뷰의 게시물 카드가 따로 구현되어 있었다 |
| 해결 | 로드뷰 전용 상태 플래그를 없애고 모드를 분리한 뒤, 지도와 로드뷰가 **같은 게시물 카드 컴포넌트와 작성 데이터**를 쓰도록 구조를 정리했다 |

#### ② 로드뷰에서 만든 마커가 엉뚱한 위치에 생김

| 구분 | 내용 |
|---|---|
| 문제 | 로드뷰에서 만든 마커가 사용자가 지도에서 고른 위치와 맞지 않았다 |
| 해결 | **지도에서 찍은 좌표로 마커를 만들고, 로드뷰에서는 고도만 조절**하도록 바꿨다. 고도는 게시물에 함께 저장한다 |

#### ③ 게시물을 고쳐도 저장되지 않음

| 구분 | 내용 |
|---|---|
| 문제 | 로드뷰 안 모달에서 게시물을 수정해도 내용이 저장되지 않았고, 사진 수정 기능은 없었다 |
| 해결 | 로그인한 아이디와 작성자가 같을 때만 수정하도록 막고, 수정 API를 `multipart/form-data`로 바꿔 **글과 사진을 함께 저장**되게 했다 |

#### ④ 한 화면에 채팅창이 두 개 뜸

| 구분 | 내용 |
|---|---|
| 문제 | 화면에 채팅창이 두 개 뜨는 오류가 있었고, 채팅 지도와 채팅 목록이 한 컴포넌트에 섞여 있었다 |
| 해결 | 채팅을 `MapChat`·`ChatList`로 나누고 `/mappost`(채팅)·`/roadpost`(게시물)의 역할을 분리한 뒤 중복으로 뜨던 채팅창을 정리했다. 두 화면은 전환 버튼 하나로 오간다 |

</details>

<details>
<summary><b>개선 방향 · 배운 점</b></summary>

<br>

| 개선 방향 | 내용 |
|---|---|
| 테스트 | 작성해 둔 인수 기준·테스트 케이스로 E2E 자동화, CI에 테스트 단계 추가 |
| 권한 | 관리자·상세 API의 역할별 접근 범위를 점검 |
| 지표 | 주변 정보 탐색 시간, 작성 전환, 재방문을 측정해 지도 중심 탐색의 효과 확인 |

- **화면의 완성과 이용 과정의 완성은 다르다.** 버튼이 보여도 권한이 없으면 실행할 수 없고, 기능이 동작해도 화면을 옮기는 사이 위치를 잃으면 사용자는 다시 탐색해야 한다.
- 그래서 기획 문서를 쓸 때 정상 결과뿐 아니라, **사용자가 작업을 마치지 못했을 때 무엇을 보존하고 어떻게 다시 시도하게 할지**까지 적는 기준을 갖게 되었다.

</details>

<br>

<a name="team"></a>
<h2 align="center">👥 팀 구성 · 일정</h2>

<p align="center">
  <img src="docs/images/readme-team-mine.png" alt="팀 구성: 최진우(Lead), 백가연(Front·기획·QA, 나), 김수현(Front), 김창진(Back), 윤소미(Back)" width="100%">
</p>

<p align="center">
  <img src="docs/images/readme-schedule.png" alt="WBS 기준 4주 일정: 분석·설계, 핵심 구현, 운영·경험, 검증·배포 (2026-06-08 ~ 07-02)" width="100%">
</p>

<details>
<summary><b>CI/CD 파이프라인 보기</b></summary>

<br>

<p align="center">
  <img src="docs/images/readme-cicd.png" alt="CI/CD 파이프라인: 이미지 빌드, EC2 배포, 정리 단계와 이벤트별 배포 규칙" width="100%">
</p>

`feature/*` → `develop` → `main` 순서로 머지하고, `main`에 백엔드·프론트엔드·`infra` 변경이 머지되면 Docker Hub에 이미지를 올린 뒤 EC2에 자동 배포한다.

</details>
