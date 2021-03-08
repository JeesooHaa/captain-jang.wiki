프로젝트 진행시 문제해결 혹은 학습한 내용을 정리하는 곳입니다. 

**Django secret key**

 프로젝트를 만들고 얼마 지나지 않아 GitGuardian에서 메일이 왔다. 'Django Secret Key'가 노출되어 있다는 내용이었다.  
 'Django Secret Key'의 역할을 찾아보니 django내의 암호화에 사용된다고 한다. 내 경우에는 기본 세팅만 한 상태였기 때문에 지금 당장은 문제될 부분이 없었다. 그래도 배포할 가능성이 있기 때문에 새로운 secret key를 만들고 노출되지 않는 방식으로 'settings.py'내의 설정을 변경했다. 

 참고 자료 
 - [초보몽키님 Django - settings.py 의 SECRET_KEY 변경 및 분리하기](https://wayhome25.github.io/django/2017/07/11/django-settings-secret-key/)
