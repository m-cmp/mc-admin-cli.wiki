## M-CMP configuration with docker-compose


```
1. 각 Framework 담당자는 README 또는 별도의 문서에 ETRI Docker Hub 기반 Docker 이미지와
   내부에서 사용하는 연계된 Docker 이미지(예:MySQL) 기반으로 구동하는 방법에 대한 가이드를 제공.
   ETRI Docker Hub : https://hub.docker.com/u/cloudbaristaorg

2. 메가존은 제공된 각 가이드 기반으로 docker-compose.yaml 파일을 구성 및 테스트
   https://github.com/m-cmp/mc-admin-cli/blob/main/conf/docker/docker-compose.yaml

3. 각 Framework 담당자는 2.에서 만들어진 docker-compose.yaml 파일을 보고 함께 보완
   토론 : https://github.com/m-cmp/mc-admin-cli/issues/6
```

### 각 Framework docker 현황
Framework별로 자체 docker 이미지 및 연관된 **docker 이미지 기반 실행 가이드** 필요 함.     
- [mc-infra-connector](https://github.com/m-cmp/mc-infra-connector) : cb-spider 이미지로 구축 예정
- [mc-infra-manager](https://github.com/m-cmp/mc-infra-manager) : cb-tumblebug 이미지로 구축 예정
- [mc-data-manager](https://github.com/m-cmp/mc-data-manager) : Docker 이미지 및 Docker 이미지 기반 실행 가이드 필요 함.
- [mc-across-service-manager](https://github.com/m-cmp/mc-across-service-manager) : Docker 이미지 및 Docker 이미지 기반 실행 가이드 필요 함.
- [mc-application-manager](https://github.com/m-cmp/mc-application-manager) : Docker 이미지 및 Docker 이미지 기반 실행 가이드 필요 함.   
[Dockerfile](https://github.com/m-cmp/mc-application-manager/blob/main/script/Dockerfile)(**?**) 파일은 있지만 내용이 이상(?)해서 <-- 검증 필요할 듯
- [mc-workflow-manager](https://github.com/m-cmp/mc-workflow-manager) : Docker 이미지 및 Docker 이미지 기반 실행 가이드 필요 함.   
[Dockerfile](https://github.com/m-cmp/mc-workflow-manager/blob/main/script/Dockerfile)(O) 파일은 있음.
- [mc-iam-manager](https://github.com/m-cmp/mc-iam-manager) : Docker 이미지 및 Docker 이미지 기반 실행 가이드 필요 함.   
[Dockerfile](https://github.com/m-cmp/mc-web-console/blob/main/Dockerfile)(O) / [Docker-compose.yml](https://github.com/m-cmp/mc-web-console/blob/main/scripts/docker-compose.yml)(O)   
- [mc-observability](https://github.com/m-cmp/mc-observability) : Docker 이미지 및 Docker 이미지 기반 실행 가이드 필요 함.
- [mc-cost-optimizer](https://github.com/m-cmp/mc-cost-optimizer) : Docker 이미지 및 Docker 이미지 기반 실행 가이드 필요 함.
- [mc-web-console](https://github.com/m-cmp/mc-web-console) : Docker 이미지 및 Docker 이미지 기반 실행 가이드 필요 함.   
[Dockerfile](https://github.com/m-cmp/mc-web-console/blob/main/Dockerfile)(O) / [Docker-compose.yml](https://github.com/m-cmp/mc-web-console/blob/main/scripts/docker-compose.yml)(O)   
   --> Docker 이미지가 제공되면 Docker-Compose기반으로 어느 정도 작업은 가능할 듯.



### 현재 상황
- cb-spider와 cb-tumblebug을 제외하면 **docker 이미지가 제공되는 프레임워크가 없음**
- 각 Framework의 구동 및 연계 설정 파악이 너무 힘듭니다.

   
### 제안사항
- 빠른 시일 내에 **Docker 이미지 및 Docker 이미지 기반 실행 Guide 제공**
- cb-tumblebug처럼 PR(커밋) 단위의 edge 버전 Docker 이미지 제공   
  (예시) [continuous-integration.yaml](https://github.com/cloud-barista/cb-tumblebug/blob/main/.github/workflows/continuous-integration.yaml) / 
[continuous-delivery.yaml](https://github.com/cloud-barista/cb-tumblebug/blob/main/.github/workflows/continuous-delivery.yaml)


### 최종 docker-compose.yaml
최종 파일 : [docker-compose.yaml](https://github.com/m-cmp/mc-admin-cli/blob/main/conf/docker/docker-compose.yaml)   
위 [docker-compose.yaml](https://github.com/m-cmp/mc-admin-cli/blob/main/conf/docker/docker-compose.yaml) 파일의 내용을 참고해서 각 프레임워크의 메인테너분들은 **잘 못되었거나 추가**되어야 할 내용들을 알려 주세요.

---
### 1. Docker-Compose 관리 개요
- 각 framework에서 docker 이미지와 **docker 이미지 기반 실행 방법**을 제공한다.
- Admin-Cli 에서 각 framework의 docker 가이드 기반으로 docker-compose를 작성 후 readyz api로 1차 테스트를 진행한다.   
최종 파일 : [docker-compose.yaml](https://github.com/m-cmp/mc-admin-cli/blob/main/conf/docker/docker-compose.yaml)

### 2. 로드맵
- 취합 ( ~ 8월 첫째주)
    - 각 Framework에서 dockerfile 및 docker 이미지 제공 시점 공지
    - 각 framework에서 설정 가이드 제공 시점 공지
    - admin cli에서 각 framework 제공 일정에 따라 docker-compose 파일 보완. (환경변수, 선행 framework 등)

- 1차 Test ( admin-cli )
    - admin cli에서 docker-compose를 실행하여 각 framework 별 readyz 호출하여 OK 확인
    - failed framework에 대한 보완

- 2차 Test ( 각 Framework )
    - 1차 Test를 통과한 Framework에 대하여 해당 Framework 담당자가 정상 동작하는지 Check.
