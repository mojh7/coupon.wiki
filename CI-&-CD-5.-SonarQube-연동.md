## SonarQube 연동

Token 생성을 위해 아래대로 들어가주면

> Administrator > MyAccount > Security

Generate Tokens아래에 token name을 설정하고 token을 생성합니다(token 값을 꼭 따로 저장해줍시다)

이후 분석을 진행하기 위한 명령을 실행할 때 sonar.login의 키로 쓰입니다

![K-20220609-612407](https://user-images.githubusercontent.com/34932546/172886712-2c450a5f-ba60-4fa0-a06a-5c3a524e6845.jpg)

프로젝트 생성을 위해

> 상단바에서 Projects > Add a proejct > Manually

위에처럼 들어오면 Project key와 Display name을 입력해야합니다

Displayname은 sonarqube web ui에서 표시되는 이름이고

Project key는 sonarqube 분석 명령어를 실행할 때 사용됩니다

![K-20220609-615340](https://user-images.githubusercontent.com/34932546/172886716-471ac2af-fc67-4a4f-864d-0e8eddc9cd23.jpg)

![K-20220609-616601](https://user-images.githubusercontent.com/34932546/172886725-13857ee5-cb20-4e33-a3be-dc9ed34ccbac.jpg)

토큰 까지 등록하면 sonarqube 분석을 실행할 수 있는 명령어 예시가 나옵니다

![K-20220609-616759](https://user-images.githubusercontent.com/34932546/172886751-451e978a-ec31-4775-8c16-788e96439bbe.jpg)

한 번 실행해보면

![K-20220609-618306](https://user-images.githubusercontent.com/34932546/172886761-5f922fa5-ebd1-4af7-8ddd-5705c3c28357.jpg)

분석이 실행된 것을 볼 수 있습니다

![K-20220609-636700](https://user-images.githubusercontent.com/34932546/172886771-61e489df-2f14-443e-8ff9-abbc74cc3613.jpg)

## Webhook 등록

Jenkins에서 SonarQube로 요청한 정적 분석의 결과를 Webhook을 통해 Jenkins으로 알려줘

QualifyGate가 응답을 받아 처리할 수 있도록 설정 해줍니다

> 프로젝트를 선택해서 들어와 우측 상단에 Project Settings > Webhooks로 들어갑니다

아래 그림 처럼 url에 `http://jenkins-url:port/sonarqube-webhook/`를 입력합니다

![K-20220609-685316](https://user-images.githubusercontent.com/34932546/172997000-321a963b-3178-4167-bd02-65c191e61d47.jpg)


## SonarQube Scanner 플러그인 설정

먼저 플러그인을 설치합니다

> Jenkins 관리 > 플러그인 설치 > 설치 가능 > SonarQube Scanner 설치

Scanner 버전 설정을 위해 아래대로 들어가면

> Jenkins 관리 > Global Tool configuration > SonarQube Scanner

Add SonarQube Scanner를 눌러서 아래 그림처럼 설정해주고 저장합니다

![K-20220609-648057](https://user-images.githubusercontent.com/34932546/172997097-d2798470-84b8-4d54-adce-4871aa88092f.jpg)

## SonarQube Server 설정

Jenkins에서 SonarQube 분석을 요청하기 위해 필요한 값들을 설정 해봅시다

먼저 위에 SonarQube에서 만든 token값으로 Credential을 만듭니다

> Jenkins 관리 > Manage Credentials > Global > Add Credentials

Kind를 Secret text로 설정하고 Secret에 아까 SonarQube에서 복사해둔 token 값을 입력하고 저장합니다

![K-20220609-679774](https://user-images.githubusercontent.com/34932546/172997101-0bfda2d6-4827-4138-9b70-d16b92c24e20.jpg)

그리고 아래 순서대로 이동합니다

> Jenkins 관리 > 시스템 설정 > SonarQube servers > Add SonarQube 클릭

Environment variables 체크 해주시고 아래 그림 처럼 입력하는데

name은 pipeline script에서 사용할 때 구분할 이름으로 쓰이고

Server Url은 SonarQube url과 port 입력

Server authentication token은 방금 위에서 만든 credential로 적용해줍니다


![K-20220609-680103](https://user-images.githubusercontent.com/34932546/172997105-cd105aa4-76b7-48fc-be4f-0fec2cb19cc1.jpg)


그리고 같은 페이지내에 Global properties에서 Environment variables를 체크하고

아래 그림 처럼 입력하고 저장합니다

![K-20220609-685938](https://user-images.githubusercontent.com/34932546/173184599-37a1ce54-67ac-4ce8-9f81-32064da62628.jpg)


이렇게 설정하면 pipeline script에서 환경변수를 활용하여 SonarQube 명령어를 사용할 수 있습니다

```
#Jenkinsfile-CI

# ... 생략 ...

stage('sonarqube analysis') {
    steps {
        withSonarQubeEnv('SonarQubeServer') {
            sh "./gradlew sonarqube \
            -Dsonar.projectKey=${env.SONAR_PROJECT_KEY} \
            -Dsonar.host.url=${env.SONAR_HOST_URL} \
            -Dsonar.login=${env.SONAR_AUTH_TOKEN}"
            echo 'SonarQube analysis'
        }
        echo 'sonarqube analysis success'
    }
}

# ... 생략 ...
```

물론  projectkey, host.url, login 정보를 `sh "./gradlew sonarqube -Dsonar.projectKey=coupon"`와 같이

script에 바로 입력해서 사용해도 실행은 되지만 script가 public한 위치에서 관리되다 보니 Jenkins 내의 환경변수로 빼서 사용하는 것이 낫다고 봅니다

## Sonar Quality Gates 플러그인 설정

> Jenkins 관리 > 플러그인 설치 > 설치 가능 > Sonar Quality Gates 설치

sonarqube가 분석을 진행하는 동안 결과를 기다리고 이후 응답받은 결과를 확인하여 빌드 실패 혹은 통과 처리를 합니다

```
#Jenkinsfile-CI

# ... 생략 ...

stage('sonarqube analysis') {
    steps {
        withSonarQubeEnv('SonarQubeServer') {
            sh "./gradlew sonarqube \
            -Dsonar.projectKey=${env.SONAR_PROJECT_KEY} \
            -Dsonar.host.url=${env.SONAR_HOST_URL} \
            -Dsonar.login=${env.SONAR_AUTH_TOKEN}"
            echo 'SonarQube analysis'
        }
        echo 'sonarqube analysis success'
    }
}

stage('quality gate') {
    steps {
        script {
            timeout(time: 5, unit: 'MINUTES') {
                qualityGate = waitForQualityGate()

                if (qualityGate.status != "OK") {
                    echo 'Quality Gate failure'
                    currentBuild.result = "FAILURE"
                }
            }
        }
        echo 'quality gate success'
    }
}

# ... 생략 ...
```

위에처럼 SonarQube analysis를 진행하고 이후 최대 timeout에 명시된 기간까지 qualityGate가 응답을 기다립니다

정적 분석에 성공하면 아래처럼 qualityGate의 상태는 `OK`로 반환됩니다

![K-20220610-599089](https://user-images.githubusercontent.com/34932546/173015294-c751dcee-2403-40f4-b0f8-e790e7e03037.jpg)


