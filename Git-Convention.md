
# Branch
## 종류

- `main`


  제품 출시 브랜치
  dev 브랜치에서 정상 작동하는 것을 merge

- `dev`


  개발 브랜치 
  기능 개발, 버그 수정
  - `feat/#기능명`


- `hotfix`


  `main`에서 발생한 버그 수정

## 예시

`develop/feat/login`


`develop/feat/comment`



# Commit
## Type
- feat: 새로운 기능 추가
- fix: 버그 수정
- docs: 문서 작성
- style: 코드 내용 변경 없이 스타일 변경
- refactor: 코드 리팩토링
- test: 테스트 코드, 리팩토링 테스트 코드 추가
- chore: 빌드 업무 수정, 패키지 매니저 수정 등 제품 코드와 무관한 코드(.gitignore, build.gradle 등) 수정
- comment: 주석 추가 및 변경
- remove: 파일, 폴더 삭제
- rename: 파일명, 폴더명 수정


## 내용 `<subject>`
마침표, 특수 기호 생략


명령조 현재 시제 사용

### 예시
`feat: 글 작성 기능 구현`

## 본문 `<body>`
선택 사항


명령조 현재 시제 사용


변경 사항의 이유 위주로 작성

