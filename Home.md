# Unistuff - 우리 학교 학생들을 위한 중고거래 플랫폼

> Unistuff 란 University(대학교) + Stuff(물건) 단어 그대로 **대학생들의 물건**을 뜻합니다. 학교 인증을 기반으로 **재학생 전용 거래 플랫폼** 입니다.

<img width="1920" alt="1" src="https://github.com/user-attachments/assets/2e6941ee-fee9-4d53-94c4-9acf09801a02" />


## 서비스 소개

저희 **세모**는 같은 대학교 학생들을 위한 안전하고 **활발한 중고거래 커뮤니티**를 지향합니다. 복잡하고 익명성이 강한 외부 중고거래 플랫폼과 달리, **학교 이메일 인증**을 통한 해당 대학교의 재학생만 이용할 수 있도록 설계되었습니다. 이를 통해 외부의 유입을 차단함으로써 안전한 거래 환경을 제공합니다. 비슷한 연령대의 대학생들로 구성된 커뮤니티 특성상, 전공 서적, 생활용품, 디지털 기기 등 공통된 수요를 가진 물품들을 중심으로 보다 활발하며 안전한 거래가 가능합니다.

### 학교 커뮤니티 중심의 거래

모든 사용자들은 학교 이메일을 통해 재학생임을 인증해야 하며 외부인의 유입 없이 대학교 구성원들끼리만 거래할 수 있어 보다 높은 신뢰도와 쉬운거래가 이루어질 수 있습니다. 익숙한 교내 또는 기숙사 주변 같이 학생들이 자주 오가는 공간에서의 직거래를 기본으로 하며 거래 과정에서 시간 낭비를 줄일 수 있습니다.

### 실시간 채팅과 동적 UI

단순 게시판 형 거래가 아니라 웹소켓(WebSocket) 기반의 실시간 채팅을 통해 판매자와 구매자 간의 즉각적인 소통을 지원합니다. 문의, 거래확정, 거래위치를 채팅 내에서 빠르게 주고 받을 수 있습니다. Next.js의 하이브리드 렌더링과 최적화된 데이터 로딩을 통해 사용자에게 빠르고 부드러운 UI/UX를 제공합니다.

### 사용자 평점 시스템

거래 후기 및 별점 시스템을 통해 판매자와 구매자 모두의 신뢰도를 가시적으로 확인할 수 있습니다. 이는 건전한 거래 문화를 조성하는 기반이 됩니다.

### 공동구매 기능

1:1 중고거래 기능뿐만 아니라 학생들 간의 공동구매 기능도 함께 제공합니다. 경제적인 부담이 큰 대학생들의 현실을 고려하여 하나의 물건을 여러개 구매하거나, 혼자 사기엔 양이 많거나 가격이 부담스러운 물품을 공동으로 구매하면 더 저렴하고 합리적인 소비가 가능합니다. 공구 참여인원 설정, 남은 인원 및 마감 시간 표시하여 공동구매 서비스를 이용할 수 있습니다.


## User Flow

```mermaid
flowchart TD
    subgraph "시작"
        A[앱 진입] --> B{온보딩 확인}
        B -- 필요함 --> C[로그인/회원가입]
        B -- 완료됨 --> D[메인 진입]
    end

    subgraph "인증"
        C --> E[소셜 로그인 및 학교 인증]
        E --> D
    end

    subgraph "메인 서비스"
        D --> F[상품 조회 및 등록]
        F --> G[채팅 시작]
    end

    subgraph "채팅 및 거래"
        G --> H[실시간 채팅]
        H --> I[거래 완료 → 후기 작성]
    end

    subgraph "마이페이지"
        D --> J[내 활동 확인 및 프로필 수정]
    end

    classDef section fill:#f0f8ff,stroke:#333,stroke-width:1.5px,color:#000;
    class A,B,C,D,E,F,G,H,I,J section;

```

## Work Flow

<img width="1920" alt="work-flow-white" src="https://github.com/user-attachments/assets/2e5d501c-c656-44b0-ad8f-48380aa51fca" />


## 프로젝트 구조

```
src/
├── app/ # Next.js App Router 기반 라우팅 및 페이지
│   ├── (auth)/ # 로그인, 회원가입 등 인증 관련 페이지
│   ├── school/ # 인증 후 접근 가능한 핵심 기능 페이지
│   │   ├── market/ # 판매, 구매, 공동구매 등 거래 기능
│   │   ├── user/   # 다른 사용자 프로필 조회
│   │   ├── chat/   # 실시간 채팅
│   │   └── myPage/ # 내 정보 및 활동 관리
│   └── layout.tsx # 전역 레이아웃 및 프로바이더 설정
│
├── components/ # 재사용 가능한 UI 컴포넌트
│   ├── common/   # 헤더, 네비게이션 등 공통 컴포넌트
│   └── ui/       # 버튼, 인풋 등 원자적 UI 요소
│
├── contexts/ # React Context API (PageHeaderContext 등)
│
├── data/ # 데이터 fetching 관련 함수 및 로직
│
├── lib/ # 인증, 유틸리티 등 핵심 비즈니스 로직
│
├── store/ # Zustand를 사용한 전역 상태 관리 (userStore)
│
└── types/ # 프로젝트 전반에서 사용되는 TypeScript 타입 정의
```

## 핵심 기능 및 흐름

1.  **회원가입 / 로그인 (`/auth`)**
- 카카오 소셜 로그인을 통한 간편한 회원가입 및 로그인
- 학교 이메일 인증을 통해 재학생 신분 확인
- Zustand를 통해 로그인 상태 및 사용자 정보를 전역으로 관리

<img width="170" alt="signup1" src="https://github.com/user-attachments/assets/d9c5815c-ffae-4bb0-a595-2b1963e7f2e2" />
<img width="170" alt="signup2" src="https://github.com/user-attachments/assets/32547cfa-a6e0-4486-861d-44f56bfe6486" />
<img width="170" alt="signup3" src="https://github.com/user-attachments/assets/789d81c2-d61d-4646-9cd9-fa6ea2d75d5c" />
<img width="170" alt="signup4" src="https://github.com/user-attachments/assets/51faacb5-3d09-49ba-8f09-45cb2a2e16dd" />
<img width="170" alt="login1" src="https://github.com/user-attachments/assets/c2b57e2e-9b08-4008-bd7f-d9111bb6821e" />


2.  **중고거래 페이지 (`/school/market`)**
- 판매/구매/공동구매 탭으로 구분된 상품 목록 제공
- 사용자는 상품 게시글 작성 시 제목, 설명, 가격, 이미지, 계좌번호 등을 입력 가능
- 공동구매일 경우 참여 인원 설정, 마감 타이머 설정까지 포함

<img width="170"  alt="product1" src="https://github.com/user-attachments/assets/c2ce3d03-92d0-4868-8ca2-de5ffdc967c2" />
<img width="170"  alt="product3" src="https://github.com/user-attachments/assets/d94d37ff-81ba-456d-b89a-6d86ec767c81" />
<img width="170" alt="new1" src="https://github.com/user-attachments/assets/10a9ce86-5e6a-43d5-9406-e77f9354dc97" />
<img width="170" alt="new2" src="https://github.com/user-attachments/assets/193efcfe-671b-4670-90f9-759574c204dd" />

3.  **실시간 채팅 (`/school/chat`)**
- 상품의 상세 페이지에서 버튼을 눌러 실시간 1:1 채팅 시작 가능
- 채팅방 생성 조건: 게시글 상세 → 채팅 버튼 클릭 시
- 채팅방 구조: 상품ID + 판매자ID + 사용자ID 등을 기반으로 고유한 채팅방 생성
- 채팅방 목록에서도 해당 채팅방 이동 가능
- 웹소켓(WebSocket)을 기반으로 판매자와 구매자 간의 1:1 실시간 대화를 지원
- 이를 통해 편하게 거래를 진행할 수 있으며 거래승인 버튼으로 거래를 완료 가능

<img width="170" alt="chatNotification" src="https://github.com/user-attachments/assets/9d8da073-2e6f-4bb3-8071-bbd07621f64f" />

<img width="170" alt="chat1" src="https://github.com/user-attachments/assets/df666ffa-19a2-48e5-9813-010bba9df1b6" />


4.  **사용자 프로필 및 후기 (`/school/user/[id]`)**
- 사용자의 판매/구매 내역 및 받은 거래 후기 확인
- 클라이언트 캐싱을 통해 불필요한 API 호출을 최소화하여 페이지 로딩 성능 최적화

<img width="170" alt="profile1" src="https://github.com/user-attachments/assets/0dc645f0-ecbc-4f79-a184-b12648b095d6" />
<img width="170" alt="profile2" src="https://github.com/user-attachments/assets/7f5957af-5d94-46e8-88ce-dcfce1a409c7" />



5.  **마이페이지 (`/school/myPage`)**
- 나의 판매/구매/관심 목록 등 모든 활동 내역을 통합 관리
- 프로필 정보(이미지, 닉네임) 수정 기능
- 내가 참여했던 거래에 대해 후기를 남길 수 있음.

* 마이페이지 이미지 
<img width="170"  alt="myPage1" src="https://github.com/user-attachments/assets/3b04aa32-5e49-4b4f-bd50-115ec41a3c26" />
<img width="170" alt="myPage2" src="https://github.com/user-attachments/assets/f81bf516-8aa9-40f4-9311-588254d6f29d" />
<img width="170" alt="myPage3" src="https://github.com/user-attachments/assets/843f7ba0-3c94-4dc2-a176-884d48916098" />
<img width="170"  alt="myPage4" src="https://github.com/user-attachments/assets/aafefbfd-d1b9-4ba2-96c0-246376ee995b" />


## Architecture Diagram

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/fa99814b-02df-4509-82bb-e7859b707db7" />


## SEMO 구성원

<table>
  <tr>
    <td align="center"><img width="190"alt="jo" src="https://github.com/user-attachments/assets/76ab8b78-cb43-4f68-b859-7637a3b83b4b" /></td>
    <td align="center"><img width="190"  alt="lee" src="https://github.com/user-attachments/assets/3b97cc23-4801-4841-b9fe-f0cb299ba398" /></td>
    <td align="center"><img width="190" alt="park" src="https://github.com/user-attachments/assets/56430266-8077-4d15-b363-8eb506b8970d" /></td>
    <td align="center"><img width="190" alt="kim" src="https://github.com/user-attachments/assets/0e81be10-d73e-48db-9789-0fa141ae9f22" /></td>
  </tr>
  <tr>
    <td align="center"><strong>팀장, PL</strong></td>
    <td align="center"><strong>팀원, PM</strong></td>
    <td align="center"><strong>팀원</strong></td>
    <td align="center"><strong>팀원</strong></td>
  </tr>
  <tr>
    <td align="center">조한솔</td>
    <td align="center">이훈진</td>
    <td align="center">박시운</td>
    <td align="center">김경민</td>
  </tr>
</table>

<br />

## 팀원 역할 분담

<!-- 팀원들의 이름과 주요 담당 역할을 아래 표에 채워주세요 -->

| 이름   | 주요 담당                                     |
| :----- | :-------------------------------------------- |
| 조한솔 | 팀장, PL, 배포, 채팅 기능                     |
| 이훈진 | PM, 마켓(판매/구매), 공동구매 기능            |
| 김경민 | 인증, ZUSTAND 관리 기능                       |
| 박시운 | 아키텍처 설계, 마이페이지, 사용자 프로필 기능 |
