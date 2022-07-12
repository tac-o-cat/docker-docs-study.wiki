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

WEEK 3
================
- 👍 헷갈리던 점이 정리가 많이 됨. 특히 도커 파일 쓰는 법 보면서 많이 배움.
- 🤔 예제를 읽을 때 어려운 부분이 몇 있었음
- 👎 열심히 읽어도 한 주 지나면 자꾸 잊어버려서 아쉬움(이런저런 정보를 인덱싱 하는 것에 의의를 두는 중..)

## Develop with Docker
### Best practices for writing Dockerfiles
- 도커파일의 각 명령은 하나의 레이어를 구성한다. 
- 컨테이너를 생성하면, 쌓인 레이어의 최상단에는 *쓸 수 있는* 레이어가 하나 추가되는데, 실행 중인 컨테이너에서 발생하는 모든 변경 사항이 writable layer에 기록된다. 
1. General guidelines and recommendations
**Create ephemeral containers**
- 최소한의 설정으로 리빌드되고 대체될 수 있는 컨테이너를 만들 것
**Understand build context**
- `docker build` 커맨드를 실행한 디렉토리가 빌드 컨텍스트(도커파일의 위치와 상관 없음). 
- 도커파일은 빌드 컨텍스트 안에 위치한 것이 기본 가정이나, `-f` 플래그를 사용하여 도커파일의 위치를 명시할 수도 있다.
- 빌드 컨텍스트에 쓸모없는 파일이 포함되어 있는지 점검할 것. 도커파일을 빌드할 때 출력되는 메시지로 빌드컨텍스트 파일 크기를 알 수 있다. (`Sending build context to Docker daemon ~`)
**Pipe Dockerfile through `stdin`**
- 디스크에 도커파일을 생성하지 않거나, 추후 유지되지 않는 도커파일을 사용해야 할 때 유용하다
```bash
# 빌드 컨텍스트는 생략, stdin으로 도커파일을 전달
docker build -t myimage:latest -<<EOF
FROM busybox
RUN echo "hello world"
EOF
```
- 파일을 이미지에 복사할 필요가 없을 때는 빌드 컨텍스트를 생략해도 좋다. 빌드 속도가 빨라짐. (c.f. 일부 파일을 빌드 컨텍스트로부터 제외하려면 dockerignore 파일에 추가할 것)
- 로컬 or 리모트의 빌드 컨텍스트를 사용하지만, 도커파일은 stdin으로 입력하려면 다음 커맨드를 사용한다.
```bash
# -f 플래그 뒤에 하이픈을 붙여서, stdin에서 도커파일을 읽도록 한다
docker build [OPTIONS] -f- 빌드_컨텍스트_패스
```
- 리모트 레포를 빌드 컨텍스트로 사용할 때, 도커는 로컬 머신에 레포지토리를 우선 클론한 후, 데몬으로 파일을 보내는 과정을 거친다. 따라서 호스트 머신에 깃이 설치되어 있어야 함.
**Exclude with .dockerignore**
**Use multi-stage builds**
- 다중 스테이지 빌드를 사용하면 중간 레이어나 파일의 갯수를 줄일 필요 없이 최종 이미지 사이즈를 크게 줄일 수 있다. 
- 이미지는 빌드 과정 중 마지막 단계에 생성되므로, 빌드 캐시를 레버리지하면 이미지 레이어를 최소화 할 수 있다. 
  - 변경 횟수가 가장 작은 레이어부터 배치하도록 할 것
**Don't install unnecessary packages**
**Decouple applications**
- 관심사에 따라 컨테이너를 쪼갤 것
**Minimize the number of layers**
- 기존 버전의 도커에서는 성능 문제로 이미지 레이어 갯수를 줄이는 것이 매우 중요했는데, 성능 면에서의 제약을 어느 정도 극복할 수 있도록 다음 기능이 추가되었다.
  - RUN/COPY/ADD 만 레이어를 만들고, 다른 명령은 일시적인 이미지만 생성한다.
  - 가능하면 다중 스테이지 빌드를 사용하고, 최종 이미지에 필요한 아티팩트만 카피할 것.
**Sort multi-line arguments**
- 인자를 여러개 사용할 경우, [영숫자식](https://ko.wikipedia.org/wiki/%EC%98%81%EC%88%AB%EC%9E%90)으로 정렬하여 가독성과 유지보수 시 편리함을 높이도록 하자. 역슬래시와 스페이스 조합도 유용함.
**Leverage build cache**
- 도커파일 명령어를 실행할 때 도커는 재사용 할 수 있는 이미지가 있는지 확인하고, 캐시가 없다면 새로운 이미지를 생성한다.
### Dockerfile instructions
**FROM** 
- 가능하면 현재 공식 이미지를 베이스로 사용할 것. 
**LABEL**
- 프로젝트 별로 이미지를 관리하고, 라이센스 정보를 기록하고, 자동화를 위한 목적 등등을 위해 이미지에 라벨을 추가할 수 있다. 
**RUN**
- RUN이 너무 길면 역슬래시로 나눠주도록 하자. 
- apt-get: 하나의 RUN 문에 update와 install을 함께 조합하여 사용해야 한다(cache-busting). 각각 사용할 경우, 캐시 문제 때문에 최신 버전을 업데이트 해오지 못할 수 있다. (두번째 빌드 시, update 커맨드가 그대로여서.. 첫 번째 빌드 시 가져온 패키지 업데이트 정보를 최신이라고 인식함)
  - 패키지 버전을 명시해서 캐시 버스팅을 할 수도 있다. 캐시 내용과 상관 없이, 늘 명시된 패키지 버전을 가져오도록 하기 때문
  - RUN 실행 후 apt 캐시를 제거하면(`rm -rf /var/lib/apt/lists/*`) apt 캐시를 날려주므로 이미지 사이즈도 줄어든다.
- 파이프 사용: 파이프를 사용하면 파이프로 연결한 명령 중 하나만 실행되어도 성공으로 처리된다. `set -o pipefail &&` 을 추가하면 파이프의 단계 중 하나라도 실패하면 실패로 처리된다. 
**CMD**
- `CMD ["executable", "param1", "param2"…]`
**EXPOSE**
- 통상 사용하는 포트 번호를 지정하도록 하자
**ENV**
- 각 ENV 명령은 새로운 중간 레이어를 생성하기 때문에, 추후 생성된 레이어에서 환경변수를 해제하지 않으면 의도치않게 계속 남아 있을 수 있다. 환경변수를 확실히 해제하려면, 설정/사용/해제를 하나의 레이어에서 하는 것이 좋다.(RUN)
**ADD or COPY**
- COPY는 로컬 파일을 컨테이너로 옮기는 기능, ADD는 그 외에도 다른 기능(로컬 한정 tar 추출(이 뭐지), 원격 url 지원)이 있으므로 보통 COPY사용을 더 권장한다. 
- COPY 시 파일은 쪼개서 하기
- ADD로 원격 url로부터 파일을 페칭하기보다 컬이나 wget을 사용하기
**ENTRYPOINT**
- 이미지의 메인 커멘드를 설정할 수 있다
**VOLUME**
**WORKDIR**
- 항상 절대경로만 사용할 것
- change directory 등으로 커맨드를 장황하게 늘리지 말고, WORKDIR을 사용하시오
**ONBUILD**
- 도커파일 빌드가 끝나면 실행되며, 현재 이미지로부터 파생된 자식 이미지를 실행한다. 부모가 자식에게 지시하는 명령

## Build images with BuildKit
## Use multi-stage builds
- 가독성 & 유지보수 면에서 좋음
### Before multi-stage builds
- 레이어에서 사용하지 않는 아티펙트를 최대한 줄여, 가능한 작은 레이어를 유지하도록 권장됨
- 개발 환경 - 프로덕션 환경으로 도커파일을 나눠, 프로덕션에서는 더 작은 이미지를 구성하도록 하는 경우가 많았음(builder pattern) -> 현재는 권장되지 않음

### use multi-stage builds
- 하나의 도커파일에 여러 개의 FROM 을 사용하여 다중 스테이지 빌드를 구성할 수 있다. 
- `FROM` 문 사용. 각 명령은 새로운 빌드 스테이지.
-  스테이지에서 스테이지로, 선별적으로 필요한 아티펙트를 복사할 수 있다. 즉 마지막 이미지에는 필요 없는 부분은 제할 수 있음.
- 빌드 과정에서의 복잡성이 크게 줄어든다 

### Name your build stages
- FROM 문에 `AS 이름`으로 빌드 스테이지 명명 가능
- COPY 시 스테이지 인덱스를 대신하여 이름을 사용할 수 있음

### Stop at specific build stage
- 특정 빌드 스테이지 디버깅 시 / 디버그 스테이지와 프로덕션 스테이지를 분리하여 프로덕션 스테이지를 린하게 유지할 수 있음 / 테스트 - 프로덕션  스테이지에 다른 데이터를 사용할 때
### Use an external image as a stage
### Use a previous stage as a new stage

## Manage images
- 도커헙  / 도커 레지스트리 

## Create a base image
### Create a simple parent image using scratch
- `FROM scratch`



