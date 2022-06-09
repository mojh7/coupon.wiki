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

Webhook 설정을 통해 Jenkins에서 sonarqube로 정적 분석을 요청하고 만들어진 결과를 Webhook을 통해 Jenkins으로 알려줘

QualifyGate가 응답을 받아 처리합니다

> 프로젝트를 선택해서 들어와 우측 상단에 Project Settings > Webhooks로 들어가줍니다

아래 그림 처럼 url에 `http://jenkins-url:port/sonarqube-webhook/`를 적어줍니다



## SonarQube Scanner 플러그인 설정

먼저 플러그인을 설치해줍니다

> Jenkins 관리 > 플러그인 설치 > 설치 가능 > SonarQube Scanner 설치

Scanner 버전 설정을 위해 아래대로 들어가면

> Jenkins 관리 > Global Tool configuration > SonarQube Scanner

Add SonarQube Scanner를 눌러서 아래 그림처럼 설정해주고 저장합니다

## Sonar Quality Gates 플러그인 설정

> Jenkins 관리 > 플러그인 설치 > 설치 가능 > Sonar Quality Gates 설치

sonarqube가 분석을 진행하는 동안 결과를 기다리고 이후 응답받은 결과를 확인하여 빌드 실패 혹은 통과 처리를 합니다