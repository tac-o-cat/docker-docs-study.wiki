# 들어가며
- 도커를 처음 공부하는 사람(=김민희)이 공식문서를 읽고, 이해한 대로 *매우 간략히* 정리하는 페이지입니다
- 문서 내용 전체 요약이 아니라 알게 된 내용 또는 특히 기억하고 싶은 부분만 골라 정리합니다
- 각 단락의 제목은 도커 공식문서를 그대로 따옵니다

WEEK 1
================
- 👍 도커의 기초 개념을 알게 되었다. 
- 👍 현재 진행 중인 사이드 프로젝트에서 도커를 사용 중인데, yaml 파일 각 라인의 의미를 알 수 있게 되었다. 기분 좋음.
- 🤔 레이어 캐싱 부분이 잘 이해되지 않는다. 복사 순서를 지정하고 ignore에 일부 디렉토리를 등록하는게 어째서 캐싱이 되는건지 궁금.
- 👎 커맨드(+ 플래그)가 많이 나왔는데, 실습을 직접 하지 못해서 헷갈림.

## Get Started
### Part 1: Getting started
- image: 
  - 컨테이너를 실행하기 위해 필요한 파일시스템/의존성/기타 설정을 포괄하는 형상
- container:
  - 이미지의 인스턴스
  - 호스트 머신의 프로세스로부터 고립된(sandboxed) 프로세스

### Part 2: Sample application
- 도커파일로 컨테이너 이미지를 만들어낸다

### Part 3: Update the application
- 업데이트된 코드(가 포함된 이미지)를 사용하여 새 컨테이너를 띄우려면?
- 기존 컨테이너 중지 -> 컨테이너 삭제 -> 새로운 컨테이너를 띄운다

### Part 4: Share the application
- 도커 레지스트리(e.g. 도커허브)를 통해 이미지 공유를 할 수 있다
- 로컬에 있는 이미지를 태그(=이름짓기) 한 다음 도커허브에 푸시
- 레지스트리에 푸시한 이미지는 play with docker라는 샌드박스에서 실행해 볼 수 있음

### Part 5: Persist the DB
- 각 컨테이너는 서로 고립되어 있다(같은 이미지를 사용한다 하더라도) → 파일 시스템도 분리되어 있다
- 컨테이너 상태에 상관 없이 데이터를 유지하기 위해 `volumes`를 이용한다.
  - 컨테이너의 특정한 파일시스템 경로를 호스트 머신과 연결해준다. 파일이 특정 컨테이너에 속한 상태가 아니므로, 컨테이너를 죽였다 살려도 데이터가 유지되고 각 컨테이너가 같은 데이터에 접근 가능해진다.
  - `docker volume inspect` 커멘드로 볼륨이 머신 어디에 있는지 확인할 수 있다. `Mountpoint`
- named volumes: 호스트의 디스크 어딘가에 있는, 이름으로 식별하는 데이터 버킷. 마운트 시점에 대해 신경쓰지 않고, 단순히 데이터를 저장하고자 할 때 유용하다.

### Part 6: Use bind mounts
- DB 유지 뿐 아니라, 마운트포인트 시점의 작업을 통제하고자 할 때 유용하다. 예를 들면….
  - Mount our source code into the container
  - Install all dependencies, including the “dev” dependencies
  - Start nodemon to watch for filesystem changes

### Part 7: Multi-container apps
- 데이터베이스는 앱과 같은 컨테이너에 있어야 하나? →🙅 분리 권장
- 각 컨테이너는 서로 격리되어 있으나, 컨테이너와 컨테이너 간 네트워킹이 가능하다.
- 컨테이너가 초기화 될 때 or 존재하는 컨테이너 간 네트워크를 설정할 수 있다.

### Part 8: Use Docker Compose
- 도커 컴포즈는 다중 컨테이너 애플리케이션을 정의하고 공유하기 위한 도구다.
- 각 서비스를 정의하는 컴포즈 파일(yaml) 작성하여 docker compose-up 커멘드로 실행.

### Part 9: Image-building best practices
- security scanning: docker scan 커맨드로 보안 취약성을 검사한다
- image layering: docker image history 커맨드로 이미지의 각 레이어에 대한 정보(생성 시간/생성 시 사용된 커맨드/크기)를 알 수 있다
- layer caching: 빌드 타임을 줄이기 위해 레이어 캐싱을 할 수 있다
  - 예제
    - package.json → 락파일 → 나머지 순서대로 복사하도록 도커파일에 설정
    - .dockerignore 에 node_modules 디렉토리 추가. COPY 시 해당 디렉토리가 생략됨
    - 첫 번째 빌드 시에는 의존성 설치, 두 번째 빌드 시에는 캐시를 사용하는 것을 아웃풋을 통해 확인할 수 있다.
- multi-stage builds: (1) 런타임 의존성과 빌드 시 의존성을 분리해주며 (2) 앱을 실행할 때 필요한 것만 제공하여 전체 이미지 사이즈를 줄인다.
  - 리액트 예제: (ssr을 하지 않는다면) 프로덕션 빌드에는 노드 환경이 필요 없으므로, 스테틱한 리소스를 ngnix 컨테이너로 쉬핑하면 됨.

### Part 10: What next
- 컨테이너 오케스트레이션
- CNCF 

WEEK 2
================
- 👍 
- 🤔 
- 👎 

## Language Spacific guides - Node.js
### Build your Node image
- BuildKit: 도커 이미지를 효율적으로 빌드하는 역할. 도커 데스크탑 설치가 되어 있다면 자동으로 활성화되어 있다.
- `docker Build`:  도커파일을 읽고, 실행하여, 도커 이미지를 생성하는 커맨드
- parser directive: 도커파일 최상단에 위치하며, 이어질 도커파일의 내용을 어떻게 처리할지 정의한다. 빌드에 레이어를 추가하지 않으므로 빌드 과정에 속하지는 않는다. 필수값은 아니다.
- syntax parser directive: 도커파일을 빌드할 때 사용하는, 도커파일 구문의 위치를 정의한다. 아래 예시는 빌드 시 버전 1 구문의 최신 릴리즈를 사용하라는 의미다. 
  ```bash 
   # syntax=docker/dockerfile:1
  ```
  BuildKit이 자동으로 빌드 전 구문 업데이트를 확인해 준다. 
- `FROM`: 커스텀 이미지가 확장(extend)할 베이스 이미지를 정의한다
  ```bash 
   FROM node:12.18.1
  ```
- `ENV`: 애플리케이션이 실행되는 환경 설정
- `WORKDIR`: 도커가 후속 커맨드를 실행시킬 기본 경로 설정
- `COPY ["<src>", "<dest>"]`: 파일 복사. 용례(1) 노드 기준으로, package.json과 package-lock.json을 이미지에 복사할 때 (2) 의존성 설치 후, 코드를 이미지에 복사할 때
- `RUN`: 커맨드 실행. `RUN npm install --production` 
- `CMD`: 컨테이너에서 이미지가 실행될 때 어떤 커맨드를 사용하는지를 설정
- `.dockerignore`: 이미지 빌드 시 ignore할 파일 목록을 명시하는 파일
- docker build의 `--tag`: 생성할 이미지를 명명하고 태그를 추가할 때 사용하는 옵셔널한 플래그.

### Run your image as a container
- 컨테이너는 호스트 머신과 분리된, 자기만의 프로세스/네트워킹/파일시스템을 갖는다. 컨테이너를 띄워 이미지를 실행할 수 있다.
- `docker run [이미지이름]`: 컨테이너에서 이미지를 실행하는 커맨드
- `--publish [호스트 포트]:[컨테이너 포트]` 플래그: 고립된 컨테이너 네트워크에 포트를 열어주는 커맨드.
- `--name [컨테이너 이름]`
- detached mode: 백그라운드에서 도커 앱을 실행하는 것을 의미. (예시 기준으로, 서버 실행한다고 계속 터미널 띄워 놓을 수는 없으니까~) `-d` 플래그.
- `docker ps`: 실행중인 프로세스 목록을 확인. `-a` 플래그를 추가하면 시스템상의 모든 컨테이너를 볼 수 있다.
- `docker stop [프로세스 이름]`: 프로세스 종료. 
- `docker restart`: 종료된 컨테이너를 다시 띄운다.
- `docker rm [컨테이너 이름]`: 컨테이너 제거. 컨테이너에서 실행 중이던 프로세스가 중지되고, 컨테이너에 대한 메타데이터가 제거된다. 

### Use containers for development
- 컨테이너와 로컬 데이터베이스
  1. 볼륨을 생성하여 데이터와 설정값을 저장하도록 하자
    ```bash
      docker volume create mongodb
      docker volume create mongodb_config
    ```
  2. 앱-데이터베이스 간의 네트워크를 생성해 주자(user-defined bridge network). 
  ```bash
    docker network create mongodb
  ```
  3. 컨테이너에서 몽고디비를 실행하고, 1,2에서 생성한 볼륨과 네트워크를 컨테이너에 연결해 주자. 
  ```bash
    docker run -it --rm -d -v mongodb:/data/db \
    -v mongodb_config:/data/configdb -p 27017:27017 \
    --network mongodb \
    --name mongodb \
    mongo

  ```
  4. 몽고디비를 사용할 수 있게 되었으니 이미지를 리빌드해준다. 
  5. 컨테이너를 실행한다. 이 때, 환경변수가 필요하다면 `-e` 플래그를 통해 설정해 준다. 
  ```bash
    docker run \
    -it --rm -d \
    --network mongodb \
    --name rest-server \
    -p 8000:8000 \
    -e CONNECTIONSTRING=mongodb://mongodb:27017/notes \
  node-docker
  ``` 
- compose로 로컬 개발하기
  - `docker run` 시에 사용할 플래그를 compose 파일에 작성하자. 예제에서 작성한 yaml파일을 실행하면, 하나의 커맨드로 몽고디비와 우리 앱을 동시에 실행할 수 있다. 

### Run your Tests using Node.js and Mocha frameworks
- `멀티 스테이지 도커파일`: 다수의 스테이지를 한 파일에 정의하도록 만들 수 있다
- `FROM node:14.15.4 as base`와 같이 베이스 이미지에 alias를 붙일 수 있음.
- `docker build -t node-docker --target test`: `--target` 플래그로 실행하고자 하는 빌드 스테이지를 명시할 수 있다.
- `RUN`: 커맨드를 실행한다는 점에서는 `CMD`와 같지만, `CMD`는 컨테이너에서 이미지를 실행(run)할 때 실행되고 `RUN`은 이미지 빌드 중 실행된다. `RUN`에 설정한 커맨드가 실패하면 빌드도 실패한다. 

### Configure CI/CD for your application
- 