# SSL 인증서
* HTTPS를 사용하기 위해서는 SSL 인증서가 필요하다.
* SSL 인증서를 발급 받는 방법은 다음과 같이 두 가지가 있다.

## 인증서 발급

### 1. 공인된 인증 기관(CA)에서 발급
* 이때 CA로부터 인증서를 발급 받기 위해서는 **도메인 주소**가 필요하다는 불편함이 있다.

### 2. 사설 인증서 발급 및 직접 인증서 생성
* 본 프로젝트에서는 _SSL 인증서를 직접 생성하는 방법_ 을 선택하여 진행했다.

## 인증서 생성

### 1. key 파일 생성
* cmd에는 `openssl` 명령어가 없어 **Git Bash**에서 진행했다.
* 프로젝트의 최상위 디렉터리에서 아래의 명령어를 입력한다.

  ```
  openssl genrsa 2048 > kodeal.key
  ```
 
### 2. crt 파일 생성
* 앞에서 생성한 key 파일을 가지고 crt 파일을 생성한다.

  ```
  openssl req -new -x509 -nodes -sha256 -days 365 -key kodeal.key > kodeal.crt
  ```

***

# Django 설정
### 1. django-sslserver 설치
* 가상 환경에 진입한 상태에서 아래의 명령어를 입력한다.
* 간혹 `django-sslserver` 버전의 호환 문제로 인해 오류가 발생할 수 있으므로 주의

  ```
  pip install django-sslserver
  ```

### 2. settings.py 설정
* INSTALLED_APPS 내에 `sslserver`를 추가한다.

### 3. .gitignore 수정 
* 생성한 key 파일과 crt 파일을 .gitignore에 추가한다.

  ![image](https://user-images.githubusercontent.com/66625672/155714946-5e75e4c8-8c35-4e98-bfd2-9465499fc717.png)

### 4. 서버 실행
* 앞서 생성한 key 파일과 crt 파일을 이용하여 서버를 실행한다.

  ```
  python manage.py runsslserver 8001 --certificate kodeal.crt --key kodeal.key
  ```

* 기존의 8000 포트는 서버 연결이 제대로 되지 않을 수 있으므로 8001 등 다른 포트로 연결한다.
* Chrome, Whale 등 브라우저 접속 시 [generate_204 화면으로 리다이렉션 되는 경우](https://tisiphone.tistory.com/282)가 있으므로 주의

***

# SSL 적용 시 문제
## httpie 테스트 불가능
- HTTPS 통신이 가능하도록 SSL 인증을 적용한 이후 **httpie를 통한 GET/POST 테스트가 불가능해졌다.**

- 예를 들어 **이메일 인증번호 전송**을 위해 가상 환경에서 다음의 코드를 입력했다고 하자.

  ```
  http post https://52.231.75.227:8001/common/signup/auth/email/comp/ email=yeseong31@naver.com
  ```

- 위의 코드를 실행하면 다음과 같이 **ERROR 문구**가 출력된다.

   ![image](https://user-images.githubusercontent.com/66625672/155845720-36cca6c9-3fef-46d4-aa99-a13fe533d102.png)

- 해결책을 알아보던 도중 다음의 사실이 확인되었다.
> 개정된 PEP 467에 따라 모든 HTTPS 통신은 통신에 필요한 인증서와 호스트명을 체크한다.<br/>
> 이때 어떠한 이유로 서버의 인증서를 검증하지 못하는 상황이 생긴다면, 위의 사진과 같은 오류 문구가 출력된다.<br/>
>
> ```
> http: error: SSLError: HTTPSConnectionPool(host='52.231.75.227', port=8001): Max retries exceeded with url: /common/signup/auth/email/comp/ (Caused by SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self signed certificate (_ssl.c:1129)'))) while doing a POST request to URL: https://52.231.75.227:8001/common/signup/auth/email/comp/
> ```
>
> 우리 프로젝트는 CA에서 생성한 인증서가 아니라 `openssl` 명령어를 사용하여 **직접 생성한** 인증서를 사용하는데<br/>
> 시스템에서는 이 인증서를 **공식적으로 신뢰하지 않아** 문제가 발생하는 것으로 보인다.

- 이 문제를 해결하기 위해서는 시스템이 우리가 사용하는 SSL 인증서를 **_신뢰할 수 있도록_** 해야 한다.

- nginx를 Django 프로젝트 내에 적용하여 인증서에 대한 문제를 해결할 수 있을 것으로 보이지만, 확실하지 않은 상황이다.

- 참고 사이트<br/>
  - [python으로 SSL/TLS 사용시 인증서 오류와 대처법
](https://lovian.tistory.com/entry/python%EC%9C%BC%EB%A1%9C-SSLTLS-%EC%82%AC%EC%9A%A9%EC%8B%9C-%EC%9D%B8%EC%A6%9D%EC%84%9C-%EC%9D%B4%EC%8A%88)<br/>
  - [파이썬에서 CERTIFICATE_VERIFY_FAILED 에러가 발생하는 경우](https://devlog.jwgo.kr/2018/04/13/how-to-unverified-ssl-in-django/)

***

# 해결

- 기존의 SSL 인증서는 해당 문제를 해결하는 데 많은 제약이 있어 팀원의 도움으로 백엔드 서버 도메인을 직접 발급받고 NGINX와 Let's Encrypt SSL을 적용하여 기존의 SSL 인증서 적용에 대한 문제를 수정했다.