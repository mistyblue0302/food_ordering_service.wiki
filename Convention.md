## Coding Convention
- java coding convention은 구글 스타일을 따른다.
- https://google.github.io/styleguide/javaguide.html
- tab / indent : 4 size

## Commit Message Convention

- 기본적으로 한글로 작성한다.

```
[#issueNumber] <type>: <title>
```

### type
- feat: 기존에 없던 기능 추가
- fix: 이슈 수정
- docs: 코드와는 상관이 없는 문서가 추가 및 수정 될 경우
- style: 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
- design: 디자인이 변경되어 해당 부분을 수정하는 코드를 짤 경우
- refactor: 코드 리팩토링할 경우
- test: 테스트 코드 관련 작업을 할 경우
- chore: 프로젝트 설정 관련 작업을 할 경우

### title
:(콜론) 뒤 공백 하나를 두고 작성한다.

## Git Branch 전략

### Github flow

main 브랜치를 중심으로 운영하고, 작업용 브랜치는 구분하지 않는 단순한 구조로 규모가 작고, 배포가 수시로 일어나는 프로젝트에 유리하다.

### 작업 흐름 

- 브랜치 생성
  - 개발, 버그, 픽스 등 어떤 이유로든 작업할 때 새로운 브랜치를 생성한다.
  - main 브랜치는 항상 최신 상태를 유지한다.
  - 새로운 브랜치는 항상 main 브랜치로부터 만든다.
  - 자신이 어떤 작업을 하고 있는지를 브랜치 이름으로 명확하게 표현한다.
- 개발, 커밋, 푸쉬
  - 커밋 메시지를 명확하게 작성한다.
  - 원격 브랜치를 수시로 push 한다.
- Pull Request 생성
  - merge 준비가 완료됐다면 main 브랜치로 반영을 요구한다.
- 테스트
  - 코드 리뷰가 끝났다면 해당 내용을 개발 서버에 배포한다.
  - 배포시 문제가 발생하면 곧장 main 브랜치의 내용을 다시 배포하여 초기화한다.
- 최종 Merge
  - 개발 서버에 배포해도 문제가 발견되지 않았다면 그대로 main 브랜치에 푸시하고 즉시 배포를 진행한다.
  - main으로 merge가 일어나면 자동으로 배포가 되도록 설정한다.

참고 내용 : [Github-Flow 전략에 대해서](https://inpa.tistory.com/entry/GIT-%E2%9A%A1%EF%B8%8F-github-flow-git-flow-%F0%9F%93%88-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EC%A0%84%EB%9E%B5#-%EA%B0%84%EB%8B%A8%ED%95%98%EA%B3%A0-%EB%AF%BC%EC%B2%A9%ED%95%9C-github-flow)