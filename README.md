# 세종대 QCD 이론 연구실 홈페이지 (1단계)

지금은 한 쪽짜리 연구실 소개 페이지이고, 구성원이 늘면 '구성원' 항목에 한 줄씩 추가한다.

| 파일 | 내용 |
|---|---|
| index.html | 영문 페이지 |
| ko.html | 국문 페이지 |
| style.css | 두 페이지 공통 스타일 |
| cv.pdf | 직접 추가 (세종대 연락처로 갱신한 CV) |
| photo.jpg | 선택. 넣으면 두 HTML의 사진 주석을 풀기 |

## 구성원 추가하기

index.html과 ko.html의 '구성원' 항목 아래에 주석(`<!-- ... -->`)으로 된 목록 예시가 있다. 첫 구성원이 생기면 "We are building the group" 문단을 지우고 주석을 풀어 이름·직위·시작 연도·연구 주제를 적는다.

## 채워 넣을 자리

노란 배경으로 보이는 대괄호 부분입니다. 다 채우면 노란 표시도 사라집니다.

- 이메일, 연구실 건물·호수, 전화번호 (두 페이지 모두)
- Google Scholar, ORCID 링크: `href="#"`를 실제 주소로 바꾸기
- 이번 학기 강의명
- cv.pdf 파일

## GitHub Pages로 올리기

1. GitHub에 로그인해 새 저장소를 만든다. 이름을 `아이디.github.io`로 하면 주소가 `https://아이디.github.io`가 된다. 연구실용으로는 GitHub 조직(organization)을 만들어 `조직이름.github.io`로 두면 나중에 구성원과 함께 관리하기 쉽다.
2. 저장소 화면의 "Add file → Upload files"로 이 폴더의 파일을 모두 올리고 Commit 한다.
3. Settings → Pages에서 Source가 "Deploy from a branch", 브랜치가 `main`, 폴더가 `/ (root)`인지 확인한다.
4. 1–2분 뒤 주소로 접속해 확인하고, 학과 교수 소개 페이지에 이 주소를 연결해 달라고 요청한다.

수정할 때는 저장소에서 파일을 열어 연필 아이콘으로 고치고 Commit 하면 바로 반영된다.
