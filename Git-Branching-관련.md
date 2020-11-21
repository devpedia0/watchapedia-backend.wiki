# Git Branching 관련
## 개요
* 브랜치는 `main` `develop` `feature` 3가지만 운용한다.

## main
* 운영 서버 배포 버전에 해당한다.
* 스프린트 주기인 1주일 단위로 develop 브랜치와 머지한다.

## develop
* 개발 서버와 스테이징 서버에 해당한다.
* 변경 시 자동 빌드되어 배포되므로 QA 및 프론트엔드 연동 테스트 가능. 
* feature 브랜치의 개발이 끝나거나 버그수정이 있을 때마다 머지한다.
* develop에 머지하기 전에는 테스트 코드 작성 및 테스트를 실시해야 한다.
* feature를 develop에 머지할 때는 커밋들을 하나로 스퀴시해서 머지한다.

## feature
* develop에서 시작한다.
* 기능 개발 및 버그 수정에 해당하는 브랜치
* feature/{name} 으로 네이밍한다.