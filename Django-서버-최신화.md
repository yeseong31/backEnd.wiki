### 1. 서버 재 부팅
* 먼저 기존에 열려 있는 **이전 버전의** 서버를 완전히 닫아야 한다.
* 다음의 명령어를 입력하여 서버를 종료한다.
  
  ```
  sudo reboot
  ```

### 2. 가상 환경 진입
* 작업을 위해 서버를 생성한 가상 환경에 들어간다.
  
  ```
  source /var/www/kodeal/venv/bin/activate
  ```

### 3. 소스 폴더 진입
* 가상 환경에 진입한 이후 프로젝트의 소스가 위치한 디렉터리(폴더)로 들어간다.
  
  ```
  cd /var/www/kodeal/backEnd
  ```

### 4. 소스 업데이트
* 프로그램 소스는 본 프로젝트의 Repository인 [Kodeal](https://github.com/kodeal/backEnd)에 Pull Request 등으로 지속적으로 업데이트 된다.
* `git pull` 명령어를 통해 서버를 구성하는 프로그램 소스를 내려받는다.

  ```
  sudo git pull
  ```

### 5. 패키지 업데이트
* Django 프로젝트의 requirements.txt 내용에 변경 사항이 있으면 다음의 명령어를 입력한다.

  ```
  sudo pip install -r requirements.txt
  ```

### 6. 서버 동작 확인
* 소스 및 패키지 업데이트까지 모두 완료되었다면 서버의 동작을 테스트한다.
* 테스트를 종료할 때에는 `Ctrl + C`를 누르면 된다.
* [HTTPS 적용](https://github.com/yeseong31/backEnd/wiki/HTTPS-%EB%B0%8F-SSL-%EC%A0%81%EC%9A%A9) 이후 서버 실행 명령어가 달라진 점에 유의할 것
> 기존
> ```
> python3 manage.py runserver 0.0.0.0:8000
> ```
> 
> 변경
> ```
> python3 manage.py runsslserver 0.0.0.0:8001 --certificate kodeal.crt --key kodeal.key
> ```

### 7. 백그라운드 실행
* 위의 명령어가 **백그라운드에서 동작**할 수 있도록 다음의 명령어를 입력한다.

  ```
  nohup python3 manage.py runsslserver 0.0.0.0:8001 --certificate kodeal.crt --key kodeal.key
  ```

***

### ※ 주의사항
* `nohup: ignoring input and appending output to ~~~`라는 문구가 출력된다면 Putty 창을 그대로 종료하면 됨

* _**서버 동작 확인**_ 도중 오류가 발생하면 Django 소스에 문제가 있음을 의미<br/>(다른 단계에서 오류가 발생하면 **서버 담당자**에게 개인적으로 연락해 주기 바람)

* 두 명 이상이 프로젝트를 수정한다면 충돌이 발생하므로 [![Slack Badge](https://img.shields.io/badge/Slack-4a154b.svg?style=flat-square&logo=Slack&logoColor=white&link=https://w1627955690-ob9739492.slack.com/ssb/redirect)](https://w1627955690-ob9739492.slack.com/ssb/redirect) 또는 [![Trello Badge](https://img.shields.io/badge/Trello-0052cc?style=flat-square&logo=Trello&logoColor=white&link=https://trello.com/b/mrg8i2EQ/roadmap/)](https://trello.com/b/mrg8i2EQ/roadmap/)에 작업 진행 상황을 알려줄 것