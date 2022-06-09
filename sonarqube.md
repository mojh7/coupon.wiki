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