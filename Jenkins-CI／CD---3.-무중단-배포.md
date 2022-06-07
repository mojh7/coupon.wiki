작성중

## Jenkins CD ?


## Health Check

## Dockerfile
Api서버의 Docker Image를 생성하기 위해 Dockerfile을 작성해야 합니다

[Dockerfile 바로가기](https://github.com/mojh7/coupon/blob/develop/Dockerfile)

```
# 새로운 build stage 초기화 및 이후 명령어를 위한 베이스 이미지 지정
FROM openjdk:8-jre-alpine

# mount point 생성
VOLUME /tmp

# 빌드시 사용하는 변수를 정의
ARG JAR_FILE=build/libs/coupon-0.0.1-SNAPSHOT.jar

# 복사
COPY ${JAR_FILE} app.jar

# Dockerfile의 빌드로 생성된 이미지에서 열어줄 포트 설정
EXPOSE 8080

# Entry
ENTRYPOINT ["java", "-Djava.security.egd=file:/dev/./urandom", "-jar", "/app.jar"]

# 해당 image의 health check와 관련된 설정
HEALTHCHECK --interval=9s --timeout=3s --retries=3 CMD wget --spider http://localhost:8080/actuator/health || exit 1
```

## Deploy 쉘스크립트

deploy.sh
```
#!/bin/bash
#deploy.sh

DOCKER_APP_NAME=api
DOCKER_COMPOSE_FILE=~/server/docker-compose.yml
NGINX_RELOAD_SCRIPT=~/docker-nginx/switch-api-server.sh

HEALTHY="(healthy)"
UNHEALTHY="(unhealthy)"

# container 생성 직후 헬스 체크 관련 변수
INTERVAL=10
RETRIES=3

# nginx 설정 수정 직후 운영 상태에서의 초기 헬스 체크 관련 변수
PROD_INTERVAL=10
PROD_RETRIES=3
PROD_START_PERIOD=3 # nginx 설정 수정 후 대기 시간

EXIST_BLUE=`docker-compose -p blue ps | grep ${HEALTHY}`

deploy() {
        SOURCE=$1
        TARGET=$2

        SOURCE_DOCKER_COMPOSE="docker-compose -p ${SOURCE} -f ${DOCKER_COMPOSE_FILE}"
        TARGET_DOCKER_COMPOSE="docker-compose -p ${TARGET} -f ${DOCKER_COMPOSE_FILE}"

        echo "${SOURCE} -> ${TARGET} deployment..."
        echo Creating ${TARGET} server...

        ${TARGET_DOCKER_COMPOSE} pull
        ${TARGET_DOCKER_COMPOSE} up -d

        echo Creating ${TARGET} server... done

        echo ${TARGET} server health check 시작, ${INTERVAL}s 간격으로 총 ${RETRIES}번 진행

        for ((count=1; count <= ${RETRIES}; count++)) do
                echo ${count} : health check
                state=`${TARGET_DOCKER_COMPOSE} ps | grep ${HEALTHY}`

                # health check 성공하면 다음 로직 수행
                if [ -n "${state}" ]; then
                        state=UP
                        break
                fi

                # count < retries
                if [ ${count} -lt ${RETRIES} ]; then
                        echo "${INTERVAL}s 대기"
                        sleep ${INTERVAL}
                fi
        done

        # 타겟 서버 health check 실패 했으면 배포 실패 처리
        if [ $state != "UP" ]; then
                ${TARGET_DOCKER_COMPOSE} stop
                echo deployment failed : 0
                exit 1
        fi

        echo helath check success

        # nginx 설정 수정, target 서버로 라우팅 설정
        bash ${NGINX_RELOAD_SCRIPT} ${TARGET}

        # nginx 설정 수정 실패
        if [ $? != 0 ]; then
                echo deployment failed : 1
                exit 1
        fi

        echo Starting ${TARGET} server service...

        echo ${TARGET} server 전환 후 이상 여부 확인

        echo ${PROD_START_PERIOD}s 대기 후 health check 시작, ${PROD_INTERVAL}s 간격으로 총 ${PROD_RETRIES}번 진행

        sleep ${PROD_START_PERIOD}

        for ((count=1; count <= ${PROD_RETRIES}; count++)) do
                echo ${count} : health check
                state=`${TARGET_DOCKER_COMPOSE} ps | grep ${UNHEALTHY}`

                # 새로 배포된 서버 서비스 도중 문제 생기면 기존 서버로 rollback
                if [ -n "${state}" ]; then
                        echo deployment failed : 2
                        bash ${NGINX_RELOAD_SCRIPT} ${SOURCE}
                        ${TARGET_DOCKER_COMPOSE} stop
                        exit 1
                fi

                # count < retries
                if [ ${count} -lt ${PROD_RETRIES} ]; then
                        echo "${PROD_INTERVAL}s 대기"
                        sleep ${PROD_INTERVAL}
                fi
        done

        echo Running ${TARGET} server is successful!

        # 기존(old) 서버 stop
        echo ${SOURCE} server stop
        ${SOURCE_DOCKER_COMPOSE} stop

        echo ${TARGET} server deployment successful!
}

# 문자열의 길이가 0이면 true, blue server 없으면 blue 타겟으로 배포
if [ -z "$EXIST_BLUE" ]; then
        deploy green blue
else
        deploy blue green
fi
```

## Nginx Reload


switch-api-server.sh
```
#!/bin/bash
#switch-api-server.sh

SITES_ENABLED_PATH=~/docker-nginx/sites-enabled

INPUT=${1:?"takes no arguments (1 given : [green | blue]"}

if [ $# != 1 ]; then
  echo -e "too many arguments\nUsage: $0 [green | blue]"
  exit 1
fi

target_state=`echo ${INPUT} | tr [A-Z] [a-z]`

if [ $target_state == "green" ]; then
  source_state=blue
elif [ $target_state == "blue" ]; then
  source_state=green
else
  echo -e "invalid arguments\nUsage: $0 [green | blue]"
  exit 1
fi

echo "${source_state} -> ${target_state} nginx reload"

cd ${SITES_ENABLED_PATH}
ln -sf ../sites-available/${target_state}.conf api-server.conf

nginx_state=`docker exec -t proxy nginx -t | grep ok`

if [ -z "${nginx_state}" ]; then
  ln -sf ../sites-available/${source_state}.conf api-server.conf
  echo nginx config test failed
  exit 1
fi

sleep 1

docker exec proxy nginx -s reload
echo nginx reload success

exit 0
```