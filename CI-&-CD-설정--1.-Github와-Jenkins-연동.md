## Access token 생성

깃헙 우측 상단 아이콘 누르고 Settings

![K-20220525-733090](https://user-images.githubusercontent.com/34932546/170253941-a0dfbb47-f35a-4884-9b09-166eaa773b11.jpg)

<br>

Developer settings -> Personal access tokens -> Generate new token 클릭

![K-20220525-733867](https://user-images.githubusercontent.com/34932546/170253979-b29b53b6-18e4-4725-8c51-78a20dae3646.jpg)
![K-20220525-735610](https://user-images.githubusercontent.com/34932546/170253991-0c3a1a34-c98b-4880-abe4-80b417aa747f.jpg)

<br>

Note에 간단하게 토큰을 구별할 내용을 적고 Select scopes에서 repo랑 admin:repo_hook 선택 후 생성

![K-20220525-738233](https://user-images.githubusercontent.com/34932546/170253996-38e558d5-62c0-4493-bdb3-741eda291001.jpg)

<br>

만들어진 키는 생성 시 한 번밖에 볼 수 없기 때문에 **꼭 따로 저장**

![K-20220525-738347](https://user-images.githubusercontent.com/34932546/170253999-3a7c277a-f04f-457a-a55a-18c5b9ec2ce1.jpg)


## Jenkins credentials 등록

jenkins에서 위에서 만든 access token으로 github에 접근할 때 쓰일 credentials을 저장해봅시다

Jenkins 관리로 들어와서 아래 그림대로 클릭한 다음

![K-20220525-740147](https://user-images.githubusercontent.com/34932546/170254525-0d9b6d99-362e-49b4-a18f-81cb7ebf36bc.jpg)
![K-20220525-740199](https://user-images.githubusercontent.com/34932546/170254534-fb7eb2d2-d42c-4575-a8f4-4d9241a4da6e.jpg)
![K-20220525-740244](https://user-images.githubusercontent.com/34932546/170254540-1e8e32a8-f52b-4d9e-868c-9a93bca1747f.jpg)
![K-20220525-740383](https://user-images.githubusercontent.com/34932546/170254544-8b8e38c5-c87c-4774-a5dd-9edca2515b9b.jpg)

<br>

kind는 Username with password 선택

username에 아무거나 적으셔도 되고

password는 위에서 토큰 생성시 저장해뒀던 키를 입력

id는 credentials 구별할 고유 id를 지정

Description에 간단하게 설명을 적으면 됩니다

![K-20220526-630422](https://user-images.githubusercontent.com/34932546/170452360-08b1fbd1-4b5d-4b21-8d52-792f300bc62b.jpg)

## Gtihub에 Deploy Key 등록

jenkins를 설치했던 서버에 들어가서 rsa 공개키/비밀키 키를 생성하고 github에 공개키를 등록해봅시다

![K-20220525-761162](https://user-images.githubusercontent.com/34932546/170287698-f9e81cbd-f3b0-44cb-be5c-b052fa6dd913.jpg)

jenkins를 docker-compose로 설치 할 때 컨테이너의 /root/.ssh 디렉토리에다가 호스트의 디렉토리를 마운트 했어 호스트의 .ssh가 있는 경로로 들어가줍니다

![K-20220526-631790](https://user-images.githubusercontent.com/34932546/170452350-3ee4dffc-9e5a-4b40-9dbd-19490bba5dfe.jpg)

`ssh-keygen -t rsa -f 생성할 경로 -C 구글id` 명령어로 RSA 공개키와 개인키를 생성합니다

`-C 구글id`에 경우 gcp의 vm에 API 서버 배포 때 필요해서 붙여줬습니다

`ssh-keygen -t rsa -f 생성할 경로` 명령어로도 key를 만들 수 있습니다

![K-20220526-632504](https://user-images.githubusercontent.com/34932546/170452373-ddc602d4-3e95-4afe-9636-90c6bdabbcb6.jpg)

<br>

`cat ssh.pub` 명령어로 공개키를 확인하고 복사합니다

![K-20220526-632578](https://user-images.githubusercontent.com/34932546/170452378-d79a4055-f4eb-4e91-9209-5fab22d9e2be.jpg)

<br>

다시 깃허브로 돌아와서 Settings > Deploy Keys > Add deploy key로 들어오고

아래 그림 처럼 위에서 복사한 공개키를 Key에 입력해주고 deploy key를 추가 해주면 됩니다

![K-20220525-834760](https://user-images.githubusercontent.com/34932546/170453943-ec3c284f-6799-4c7a-bfcf-3f6613559be5.jpg)


## Webhook 등록

push 이벤트가 발생 되면 jenkins로 요청이 갈 수 있게 webhook 설정을 해봅시다 

Settings > Webhook > Add webhook 으로 들어와

아래 처럼 Content type은 json으로 해주고

Payload URL에 `http://jenkins주소/github-webhook/` 을 입력하면 됩니다

![K-20220525-817978](https://user-images.githubusercontent.com/34932546/170288606-7b892365-877b-4505-b5dc-b054d0e9d4c1.jpg)

제대로 설정이 됐으면 아래 그림의 빨간색 테두리에 있는 초록색 체크 모양을 볼 수 있습니다

![K-20220525-823817](https://user-images.githubusercontent.com/34932546/170290416-f990970b-dbc2-4d70-9dfd-a759ac5b73c1.jpg)

