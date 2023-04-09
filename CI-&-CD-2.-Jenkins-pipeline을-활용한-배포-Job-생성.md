## item 생성

develop branch에 commit이 push되면 배포 작업이 진행되도록 해봅시다

jenkins에 들어가서 좌측에 `새로운 Item` 버튼을 클릭해서

아래 그림처럼 item 이름을 설정하고 Pipeline을 체크하고 item을 만들어줍니다

![K-20220525-856682](https://user-images.githubusercontent.com/34932546/170298407-82859311-5bed-4298-9482-cf80004e88a3.jpg)

<br>

item에 대한 설정을 할 수 있는 페이지로 넘어가는데

Github project에 프로젝트 저장소 url을 입력합니다

![K-20220526-005270](https://user-images.githubusercontent.com/34932546/170298415-12488fca-a530-45c0-819f-a57d72b95311.jpg)

<br>

Gtihub hook trigger for GITScm polling을 체크 하고

![K-20220526-005441](https://user-images.githubusercontent.com/34932546/170298427-f83b283e-9558-46bc-abe3-3782e301a3be.jpg)

<br>

`Pipeline script`으로 선택하면 script 칸에 작성된 내용을 토대로 바로 작업이 진행되고

![K-20220526-006576](https://user-images.githubusercontent.com/34932546/170298431-e5c4336a-7705-454d-a816-2437affbb94f.jpg)

<br>

Github에서 Pipeline script(jenkinsfile)을 관리하는 방법을 택해서 해당 script을 불러와서 사용하기 위해 `Pipeline script from SCM`으로 선택해줍니다

SCM은 Git을 선택하고 Repository URL에 프로젝트 주소.git 형태로 적고

이전에 1. Github와 Jenkins 연동 글에서 만들었던 Credentials을 설정 해줍니다


![K-20220526-633458](https://user-images.githubusercontent.com/34932546/170452382-e4d6649f-9c4d-42f5-9639-e628818f7d23.jpg)

<br>

Branch Specifier에 `*/develop`을 기입하는데 변경을 감지할 branch 관련해서 작성해주면 됩니다

만약 공백으로 두면 모든 branche의 변경 사항을 감지하게 됩니다

Script Path의 사용할 script의 경로와 파일명을 작성 해주면 됩니다

프로젝트의 최상단에 바로 script가 있어서 script 파일명만 적어줬습니다

![K-20220526-008769](https://user-images.githubusercontent.com/34932546/170298453-9fe64384-af85-4f64-991a-a83e8dc2083f.jpg)

<br>

![K-20220526-012674](https://user-images.githubusercontent.com/34932546/170298458-a01eaf10-5273-400e-ad5b-d729dfa4df2c.jpg)

<br>

`지금 빌드`를 눌러서 잘되는지 확인 할 수 있습니다

![K-20220526-646355](https://user-images.githubusercontent.com/34932546/170455173-81a4e1c8-6fc3-4168-abae-21b9097aaa87.jpg)

## Docker Pipeline

배포 파이프라인([Jenkinsfile-CD](https://github.com/mojh7/coupon/blob/develop/Jenkinsfile-CD))은 아래 순서로 진행됩니다

> Gradle build & test > docker image 빌드 > 만든 image docker hub에 push > 배포할 서버의 ssh 접근 후 deploy.sh 쉘 스크립트 실행

<br>

**Docker Pipeline 플러그인**을 설치해서 script내에서 도커 관련 작업을 진행할 수 있도록 해봅시다 플러그인 설치는

> Jenkins 관리 > 플러그인 관리 > 설치 가능 > Docker Pipeline 검색 > 설치 후 Jenkins 재시작

<br>

docker hub에 접속할 수 있도록 docker hub 계정 id와 password로 이루어진 credential을 등록 해봅시다

<br>

## Docker hub 접속을 위한 Credential 등록

이전에 github token을 등록 했던 것과 비슷하게 아래 순서로 들어갑니다

> Jenkins 관리 > Manage Credentials > Global > Add Credentials

<br>

username에 docker hub 계정 id

password에 docker hub 계정 password

id는 docker-hub

적어주면 되는데 배포 스크립트에서 환경 변수로 `REGISTRY_CREDENTIAL = 'docker-hub'`라고 사용합니다

credential 구분할 id로 `docker-hub`라고 스크립트를 작성했기에 credentails 설정 시 id에 맞게 적어주면 됩니다

```
#Jenkinsfile-CD

... 생략

environment {
    REGISTRY_CREDENTIAL = 'docker-hub'
    CURRENT_DATE = sh(returnStdout: true, script: 'date +%y%m%d').trim()
    TAG = "$CURRENT_DATE.$BUILD_NUMBER"
    dockerImage = ''
}

... 생략 ...

stage('push docker image') {
    steps {
        script {
            docker.withRegistry('', REGISTRY_CREDENTIAL) {
                dockerImage.push("$TAG")
                dockerImage.push('latest')
            }
        }
        echo 'push docker image success'
    }
}
```

![K-20220526-657016](https://user-images.githubusercontent.com/34932546/170457910-2ab459c7-950f-4ea6-a2e2-dcaf38180460.jpg)

추가로 pipeline에서 docker image name을 직접 적어써도 되지만 아래처럼 `"$IMAGE_NAME"` 환경 변수에 적어놓고 쓰고 있어서
환경변수에 `IMAGE_NAME`에 대한 값을 설정해줍니다

```
stage('build docker image') {
    steps {
        script {
            dockerImage = docker.build("$IMAGE_NAME")
        }
        echo 'build docker image success'
    }
}
```

![K-20220624-718456](https://user-images.githubusercontent.com/34932546/175521394-760b7eb2-5213-43b2-9f00-37e4233cf73c.jpg)

## 원격 서버 SSH

SSH Pipeline Steps 플러그인 설치

> Jenkins 관리 > 플러그인 관리 > 설치 가능 > SSH Pipeline Steps 검색 > 설치 후 Jenkins 재시작

## 원격 서버 SSH 접속(삭제 예정)

Jenkins에서 `Publish Over SSH` 플러그인을 통해 API 서버를 배포할 원격 VM에 SSH로 접속해봅시다

> Jenkins 관리 > 플러그인 관리 > 설치 가능 > Pulish Over SSH 검색 > 설치 후 Jenkins 재시작

설치 후 Jenkisn 관리 > 시스템 설정 > Publish over SSH 에서

Key 박스에다가 개인키를 입력하면 되는데 -----BEGIN RSA PRIVATE KEY----- 부터 그림 처럼 END 까지 다 복사 붙여넣기 해야됩니다

![K-20220526-669824](https://user-images.githubusercontent.com/34932546/170465318-4308a0f3-f61d-4333-8c40-7d4c8dd4280d.jpg)

<br>

접속할 원격 서버의 정보가 필요합니다.

Name은 스크립트에서 구분할 수 있는 id 역할을 합니다

이번 프로젝트에서 API 서버를 2개 사용할 예정이라 아래 그림 같이 서버 정보를 `web1`, `web2` 두 개 만들어줬습니다

![K-20220526-671248](https://user-images.githubusercontent.com/34932546/170465326-bc949946-f42e-405e-a9ba-ca6621683cbc.jpg)

<br>

GCP의 메타데이터에 들어가서 공개키 정보를 입력해줍니다

![K-20220526-672497](https://user-images.githubusercontent.com/34932546/170465352-c2dc73a6-25c4-42c5-8464-3fd4b29f49bc.jpg)

<br>

API 서버에 SSH 접속을 하고 Deploy.sh을 실행해서 배포 작업을 진행합니다

```
#Jenkinsfile-CD

... 생략

def publishOverSSH(SERVER_CONFIG_NAME) {
    sshPublisher(
        continueOnError: false, // 서버에 문제 발생 시 진행 여부
        failOnError: true, // 서버에 배포시 문제가 생기면 빌드 실패로 표시 여부
        publishers:[
            sshPublisherDesc(
                configName: "${SERVER_CONFIG_NAME}",
                verbose: true,
                transfers: [
                    sshTransfer(
                        execCommand: "bash deploy.sh" // 원격 서버 실행할 명령어
                    )
                ]
            )
        ]
    )
}

... 생략 ...

stage('deploy') {
    steps {
        script {
            def serverList = ["web1", "web2"]
            for (server in serverList) {
                stage(server) {
                    publishOverSSH(server)
                }
            }
        }
        echo 'deploy success'
    }
}
```
