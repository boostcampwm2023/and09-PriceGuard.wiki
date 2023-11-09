### Git branch 전략

- `release` : 배포가 진행되는 브랜치
- `develop` : default 브랜치. Android, Backend dev브랜치들이 merge될 브랜치
- `dev/and` : Android 관련 feature 브랜치에서 구현된 기능들이 merge될 브랜치
- `dev/be` : BackEnd 관련 feature 브랜치에서 구현된 기능들이 merge될 브랜치
- `feat/and/*` : Android 기능을 개발하는 브랜치
- `feat/be/*` : BackEnd 기능을 개발하는 브랜치


<img width="800px" src="https://github.com/boostcampwm2023/and09-PriceGuard/assets/27392567/d528f9a9-8729-4d39-9534-5dbf65c7c569" />


dev/and 와 dev/be의 병합 작업은 매주 팀 회고 시간 혹은 그 전에 진행한다. 반드시 양쪽 팀원 중 과반이 모인 상태에서 진행한다.

### Git commit 규칙

- fix : 버그, 오류 해결
- feat : 새로운 기능 구현
- docs : README나 WIKI 등의 문서 개정
- refactor : 내부 로직은 변경 하지 않고 기존의 코드를 개선하는 리팩토링 시
- chore : build와 관련된 부분, 패키지 매니저 설정 등 여러가지 production code와 무관한 부분들 수정
- test : 테스트 코드 추가
- init : 프로젝트 생성 및 초기화
- setup : 프로젝트 관련 설정 변경

### pull request 규칙

```
제목 : 한 문장 요약
본문 내용

Resolves #이슈번호
## 진행 내용
## 스크린샷 (선택)

```

담당 분야 리뷰어 요청하기


### issue 템플릿

```
### 요구사항

*어떤 기능이 구현되어야하는지 적어주세요*



### 추가 자료

*추가 링크 및 자료는 여기 적어주세요*

```
