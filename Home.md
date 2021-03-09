프로젝트 진행시 문제해결 혹은 학습한 내용을 정리하는 곳입니다. 

**Django secret key**

 프로젝트를 만들고 얼마 지나지 않아 GitGuardian에서 메일이 왔다. 'Django Secret Key'가 노출되어 있다는 내용이었다.  
 'Django Secret Key'의 역할을 찾아보니 django내의 암호화에 사용된다고 한다. 내 경우에는 기본 세팅만 한 상태였기 때문에 지금 당장은 문제될 부분이 없었다. 그래도 배포할 가능성이 있기 때문에 새로운 secret key를 만들고 노출되지 않는 방식으로 'settings.py'내의 설정을 변경했다. 

 참고 자료 
 - [초보몽키님 Django - settings.py 의 SECRET_KEY 변경 및 분리하기](https://wayhome25.github.io/django/2017/07/11/django-settings-secret-key/)

**Django-html format problem**

 보통 html파일을 저장할 때 prettier를 이용해 자동 포메팅되도록 하는데 django-html 파일에서는 문제가 발생했다.  
 ```django-html
 {% extends 'base.html' %} {% block content %}
 
 {% endblock %}
 ```
 block이 extends 뒤에 붙어버린다...prettier 레포지토리를 가보니 문제에 대한 이야기는 있지만 깔끔한 해결책이 있어보이지는 않았다.  
 문제를 해결하는 가장 간단한 해결책은 prettier옵션에서 'django-html'파일 형식을 제외하는 방식이지만, 이 경우에 html 태그들도 포메팅이 안되서 불만족스럽다. 
 ```json
 // setting.json 

    ...
    "prettier.disableLanguages": ["django-html"],
    ...
 ```
 다른 방법은 beautify를 사용하는 것이다. 평소에 prettier에 불만이 없어서 고려하지 않았었는데 'django-html'에서는 beautify가 더 나은 것 같다. block, html 태그 포메팅 모두 정상 작동한다. 
 ```json
 // setting.json 

    ...
    "beautify.language": {
        "html": [
            "html",
            "django-html",
        ]
    },

    "[django-html]": {
        "editor.tabSize": 2,
        "editor.formatOnSave": true,
        "editor.defaultFormatter": "HookyQR.beautify"
    },
    ...
 ```

 참고 자료 
 - [prettier No Django template tags support](https://github.com/prettier/prettier/issues/5581)
 - [stackoverflow Prettier vscode extenstion not support django template](https://stackoverflow.com/questions/59930590/prettier-vscode-extension-not-support-django-template-tags-tag)
 - [stackoverflow There is no document formatter for django html files](https://stackoverflow.com/questions/55175822/there-is-no-document-formatter-for-django-html-files-installed)
