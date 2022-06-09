
## Jenkins CI ?

## GitHub Pull Request Builder 플러그인과 CI Job 생성

GitHub Pull Request Builder 플러그인 설치

> Jenkins 관리 > 플러그인 설치 > 설치 가능 > GitHub Pull Request Builder 설치

새로 item을 만들어서 CI Job을 정의 해봅시다

![K-20220527-470596](https://user-images.githubusercontent.com/34932546/170692302-35f17496-ce81-4df6-ae7e-3aba1340bf37.jpg)

<br>

아래 그림을 참고해서 설정해주세요

![K-20220527-473064](https://user-images.githubusercontent.com/34932546/170692308-f579a623-aadd-4deb-8c90-0580939266ee.jpg)

<br>

admin list에 적은 계정이 PR을 요청하면 자동으로 빌드가 실행되므로 제 github 계정 아이디를 적었습니다

![K-20220527-474880](https://user-images.githubusercontent.com/34932546/170692315-30b150f6-5852-47cb-bca5-f92de11680bc.jpg)

<br>

Credentials 아래에 + Add 버튼과 고급... 버튼이 있는데 고급... 버튼을 누르면 Name과 Refsepc이 있습니다

여기서 Refspec에 `+refs/pull/*:refs/remotes/origin/pr/*` 를 적어주시면 됩니다

![K-20220527-475537](https://user-images.githubusercontent.com/34932546/170692323-6c767666-91c6-42a0-8ec1-accc7287deca.jpg)

<br>

Branch Specifier에 `${sha1}` 입력하시고

Script path에 CI 작업에 쓰일 script의 경로와 파일명을 적어주시면 됩니다

![K-20220527-476481](https://user-images.githubusercontent.com/34932546/170692327-163e5a02-f876-4b27-8541-117336cba1e9.jpg)

<br>

생성하고 보면 자동으로 webhook이 설정된 것을 볼 수 있습니다

![K-20220527-726026](https://user-images.githubusercontent.com/34932546/170692337-fdaea473-850e-4b54-8c0e-2b91954f2052.jpg)

## JaCoCo

[JaCoCo 설정](https://github.com/mojh7/coupon/wiki/JaCoCo)

## SonarQube 연동

Token 생성을 위해 아래대로 들어가주면

> Administrator > MyAccount > Security

Generate Tokens아래에 token name을 설정하고 token을 생성합니다(token 값을 꼭 따로 저장해줍시다)

프로젝트 생성을 위해

> 상단바에서 Projects > Add a proejct > Manually

위에처럼 들어오면 Project key와 Display name을 입력해야합니다

Displayname은 sonarqube web ui에서 표시되는 이름이고

Project key는 sonarqube 분석 명령어를 실행할 때 사용됩니다


## Branch protection rules