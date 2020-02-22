### Docker compose란?
- 컨테이너를 이용한 서비스의 개발과 CI를 위해 여러개의 컨테이너를 하나의 프로젝트로서 다룰 수 있는 작업 환경을 제공
- 여러개의 컨테이너 옵션과 환경을 정의한 파일을 읽어 컨테이너를 순차적으로 생성
- 설정 파일은 run 명령어의 옵션을 그대로 사용, 컨테의너 의존성, 네트워크 볼륨 등 정의 가능
- 스웜 모드와 비슷하게 컨테이너 수를 유동적 조절 가능, 컨테이너 서비스의 디스커버리도 자동

### 설치
- https://docs.docker.com/compose/install
```sh
curl -L https://github.com/docker/compose/releases/download/1.25.4/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose 
chmod +x /usr/local/bin/docker-compose

# Note: If the command docker-compose fails after installation, check your path. You can also create a symbolic link to /usr/bin or any other directory in your path.
sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
```

### 기본 docker-compose.yml 파일
- 실행 중 도커 컨테이너 모두 종료 
```sh 
docker stop $(docker ps -a -q)
docker rm $(docker ps -a -q)
```
- docker-compose.yml 파일
```sh
version: '3.0' # yaml파일 버전 1.2, 2.1, 3.0등이 있음 도커 컴포즈 1.8은 2, 1.10은 3.0 가능하면 최신버전 사용, 릴리즈 페이지에서 확인 가능
services: # 생성될 컨테이너들을 묶어놓는 단위
  web:  # 생성될 서비스의 이름
    image: alicek106/composetest:web
    ports:
      - "80:80"
    links:
      - mysql:db
    command: apachectl -DFOREGROUND
  mysql: # 생성될 서비스의 이름
    image: alicek106/composetest:mysql
    command: mysqld

## 실행 명령어
docker-compose up

## 하나의 서비스에는 여러개의 컨테이너가 존재할 수 있으므로 차례대로 증가하는 컨테이너의 번호를 붙여 서비스 내의 컨테이너 구별.
docker-compose scale mysql=2 
docker-compose ps

## 프로젝트 삭제
docker-compose down

## -p 옵션 사용시 프로젝트 이름을 명시 가능
docker-compose -p myproject up -d
docker-compose -p myproject ps
docker-compose -p myproject down
```

### Docker compose 활용 
- 기본적으로 현재 디렉터리 또는 상위 디렉터리에서 docker-compose.yml이라는 이름의 yaml파일을 찾아 컨테이너 생성
  - -f옵션을 사용하면 파일 위치 지정 가능 ``` docker-compose \ -f /home/xxx/my_compose_file.yml \ up -d ``` -p옵션과 함께 사용 가능  
- YAML 파일 작성
  - 크게 버전, 서비스, 볼륨, 네트워크 4가지를 정의하는 항목으로 구성되며 가장 많이 사용하는 것은 서비스 정의이며, 볼륨 정의와 네트워크 정의는 서비스로 생성도니 컨테이너에 선택적으로 사용
  1. 버전 정의
  2. 서비스 정의



