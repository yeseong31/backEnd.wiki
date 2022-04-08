# my_settings.py 설정
- Django에서 데이터베이스에 접속하기 위해서는 먼저 **settings.py**의 `DATABASES` 부분에 값을 설정해야 한다.
- 우리 프로젝트의 경우 해당 부분이 **config/my_settings.py** 파일에 위치해 있으므로 이 파일을 수정하여 데이터베이스에 접근할 수 있다.

  ```python
  """config/settings.py"""
  import config.my_settings as my_settings    
  
  # SECURITY WARNING: keep the secret key used in production secret!
  SECRET_KEY = my_settings.SECRET_KEY
  
  # Database
  # https://docs.djangoproject.com/en/3.1/ref/settings/#databases
  DATABASES = my_settings.DATABASES
  ```

  ```python
  """config/my_settings.py"""
  DATABASES = {
      'default': {         
          'ENGINE': 'django.db.backends.mysql',   
          'NAME': '',                       # database 이름
          'USER': '',                        # user 이름
          'PASSWORD': '',              # 비밀번호
          'HOST': '',                       # 호스트
          'PORT': '',                       # Port 번호
      }
  }  

  # SECURITY WARNING: keep the secret key used in production secret!
  SECRET_KEY = os.environ.get('DJANGO_SECRET_KEY', '')    # 본인의 SECRET_KEY를 두 번째 인자로 전달
  ```

# 외부 DB 불러오기
- 데이터베이스를 불러오기 전, `pip install mysqlclient` 명령어로 DB를 사용할 수 있도록 라이브러리를 설치한다.
- 이후 다음의 명령어를 사용하여 외부의 DB를 프로젝트의 model로 사용할 수 있도록 할 수 있다.

  ```cmd
  python manage.py inspectdb > 'kodeal/models.py' --database 'default'
  ```