<div align="center">

# 🛒 Market Kurly Clone

**마켓컬리의 쇼핑 흐름을 React로 구현한 개인 프로젝트**

<img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=222" alt="React" />
<img src="https://img.shields.io/badge/React_Router-CA4245?style=flat-square&logo=reactrouter&logoColor=white" alt="React Router" />
<img src="https://img.shields.io/badge/Axios-5A29E4?style=flat-square&logo=axios&logoColor=white" alt="Axios" />
<img src="https://img.shields.io/badge/Sass-CC6699?style=flat-square&logo=sass&logoColor=white" alt="Sass" />
<img src="https://img.shields.io/badge/jQuery-0769AD?style=flat-square&logo=jquery&logoColor=white" alt="jQuery" />

[배포 페이지 보기](https://gyuwonlee.github.io/kurly/)

</div>

> [!NOTE]
> 학습용 클론 프로젝트이며 실제 마켓컬리와 관련이 없습니다. 회원가입 화면에 실제 개인정보나 사용 중인 비밀번호를 입력하지 마세요.

## 📌 프로젝트 소개

상품을 둘러보고, 정렬하고, 최근 본 상품을 다시 찾고, 회원가입하는 쇼핑몰의 흐름을 구현했습니다.
화면을 컴포넌트로 나누고, 상품 정보는 JSON 파일로 분리해 Axios로 불러옵니다.

| 항목 | 내용 |
| :--- | :--- |
| 인원 | 1인 개인 프로젝트 |
| 배포 | 2023.09, GitHub Pages |
| 화면 | 메인, 신상품, 베스트, 알뜰쇼핑, 특가혜택, 회원가입 |

## 🖼️ 화면

<p align="center">
  <img src="docs/images/main.jpg" width="800" alt="메인 화면" />
</p>

| 상품 목록 | 회원가입 |
| :---: | :---: |
| <img src="docs/images/list.jpg" width="400" alt="베스트 상품 목록 화면" /> | <img src="docs/images/signup.jpg" width="400" alt="회원가입 화면" /> |

## ✨ 주요 기능

### 상품 목록
- 신상품, 베스트, 알뜰쇼핑 상품을 JSON에서 불러와 할인율을 적용한 판매가 계산
- 상품명, 할인율, 낮은 가격, 높은 가격 기준 정렬
- 한 페이지에 6개씩 보여주는 페이지네이션, 페이지 번호는 5개씩 묶어 이동

### 최근 본 상품
- 클릭한 상품을 `localStorage`에 저장해 새로고침해도 유지
- 상품 번호를 비교해 이미 본 상품은 중복 저장하지 않음
- 화면 옆 퀵메뉴에서 위아래로 넘기며 확인

### 회원가입
- 정규표현식으로 아이디, 비밀번호, 이메일, 휴대폰 번호 형식 검사
- 서버 API로 아이디와 이메일 중복 확인
- 생년월일 검사, 약관 전체 동의와 개별 동의 처리
- 휴대폰 인증 흐름 구현 (문자를 보내지 않고 화면에 인증번호를 표시하는 모의 인증)

### 메인과 공통 화면
- 상품 슬라이드와 특가 종료 시각까지 남은 시간을 계산하는 타이머
- 스크롤 위치에 따라 바뀌는 헤더와 퀵메뉴
- 다음 우편번호 서비스로 배송지 검색, `sessionStorage`에 주소 저장
- 안내 창의 "다시 안 보기"를 쿠키로 3일간 유지

## 💡 구현하면서 신경 쓴 점

**여러 화면이 함께 쓰는 상태**<br>
최근 본 상품, 확인 창, 배송지는 여러 컴포넌트에서 사용합니다. 최상위 컴포넌트에서 관리하고 Context API로 전달해 props를 단계마다 넘기지 않도록 했습니다.

**데이터 성격에 맞는 저장소**

| 데이터 | 저장소 | 이유 |
| :--- | :--- | :--- |
| 최근 본 상품 | `localStorage` | 브라우저를 닫아도 유지 |
| 배송지 | `sessionStorage` | 현재 탭에서만 유지 |
| 안내 창 숨김 | Cookie | 만료일이 지나면 다시 표시 |

## 🛠 기술 스택

| 분야 | 기술 |
| :--- | :--- |
| UI | React, React Router 6, Context API |
| 스타일 | Sass, CSS |
| 데이터 | Axios, JSON |
| 라이브러리 | jQuery, react-daum-postcode |
| 배포 | GitHub Pages |

## 📁 저장소 구조

`src/`에 React 원본 코드가, 나머지 폴더에 GitHub Pages 배포용 빌드 결과물이 들어 있습니다.

```text
kurly
├── src/            # React 원본 코드 (컴포넌트, Context)
│   ├── index.js
│   └── components/
│       ├── WrapComponent.jsx
│       ├── context/        # 최근 본 상품 Context
│       └── wrap/           # 헤더·푸터·메인 섹션·서브 페이지(회원가입 등)
├── index.html      # 진입 페이지
├── static/         # React 빌드 결과물
├── data/           # 메인 슬라이드와 상품 목록 JSON
├── scss/, css/     # 스타일
├── js/lib/         # 외부 라이브러리
└── docs/images/    # README 이미지
```

> `src/`는 배포 빌드에 포함된 소스맵에서 복원한 코드입니다. `package.json`이 없어 이 저장소만으로는 다시 빌드할 수 없습니다.

## 🔧 남은 과제

- 카테고리, 브랜드 필터는 화면만 구현되어 있어 실제 상품 필터링 연결
- 로그인, 공지사항 화면 구현
- 상품 목록 세 화면에 반복되는 정렬과 페이지네이션을 공통 컴포넌트로 분리
