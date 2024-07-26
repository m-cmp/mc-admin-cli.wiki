## M-CMP configuration with docker-compose

<br>


```
- 각 Framework에서 제공하는 dockerfile을 기반으로 Docker-Compose를 구성
```

- ** 분석 현황 : **
Framework별로 dockerfile & readMe 등의 환경설정 가이드
. mc-infra-connector : ? < mc-infra-manager 안에 포함이 되는 것인지 >
. mc-infra-manager : ? < cb-tumblebug에는 dockerfile이 있음. tumblebug을 바라봐야 하는지 >
. mc-data-manager : dockerfile(X)
. mc-across-service-manager : dockerfile(X)
. mc-application-manager : dockerfile(X)
. mc-workflow-manager : dockerfile(X)
. mc-iam-manager : dockerfile(O)
. mc-observability : dockerfile(X)
. mc-cost-optimizer : dockerfile(X)
. mc-web-console : dockerfile(O)

---
### 1. Docker-Compose 관리 개요
- 각 framework에서 dockerfile을 제공한다.
- 각 framework에서 dockerfile 설정 & 실행방법을 제공한다.
- Admin-Cli 에서 /conf/docker/docker-compose.yaml 로 모든 framework의 docker설정을 취합한다.

### 2. 로드맵
- 취합 ( ~ 8월 첫째주)
    - 각 Framework에서 dockerfile 제공 시점 공지
    - 각 framework에서 설정 가이드 제공 시점 공지
    - admin cli에서 dockerfile 제공 일정에 따라 docker-compose 파일 보완.(환경변수, 선행 framework 등)

- 1차 Test ( admin-cli )
    - admin cli에서 docker-compose를 실행하여 각 framework 별 readyz 호출하여 OK 확인
    - failed framework에 대한 보완

- 2차 Test ( 각 Framework )
    - 1차 Test를 통과한 Framework에 대하여 해당 Framework 담당자가 정상동작하는지 Check.


