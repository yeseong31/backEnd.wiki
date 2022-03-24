# 1. 문제 상황
* 가끔씩 데이터베이스(HeidiSQL)에 접속하거나 프론트엔드 단에서 로그인 시도 시 다음의 문구와 함께 진행이 불가능한 경우가 지속되었다.

  ```
  ERROR 2003 (HY000): Can't connect to MySQL server on '...' (111)
  ```

* 특이한 점은 특정 환경(본인의 경우에는 집)에서는 문제 없이 데이터베이스의 사용이 가능했지만, 학교나 외부 환경에서는 대부분 접속이 불가능했다는 것이다.

  <img width="505" alt="image" src="https://user-images.githubusercontent.com/66625672/159839041-a0869176-7f14-45e3-bc88-1620d4d67ba6.png">

* MariaDB 또는 mysql이 PC에 설치된 상태에서 다음의 쿼리문으로 데이터베이스에 접근해 보았다.

  ```
  mysql -h [Kodeal 백엔드 IP] -u [사용자이름] -p [데이터베이스이름]
  ```

* 그리고 내 정보로 로컬에서만 접근 가능하여 생기는 문제인지 다음의 쿼리문으로 확인했다.

  ```mysql
  select Host, User, plugin, authentication_string FROM mysql.user;
  ```

  ![image](https://user-images.githubusercontent.com/66625672/159717260-89d397fe-0d59-46cd-bfb8-0deb323d3f63.png)

* root 계정으로는 로컬로 설정되어 있었고, **내 정보**는 **% 표시**, 즉 localhost를 제외한 모든 IP로 설정되어 있었다.

* 뭐가 문제지...
  - 참고1: https://zetawiki.com/wiki/MySQL_ERROR_2003_(HY000):_Can%27t_connect_to_MySQL_server_on
  - 참고2: [MySQL 외부 접속 불가능 현상 해결 방법 (접근 권한)](https://veneas.tistory.com/entry/MySQL-MySQL-%EC%99%B8%EB%B6%80-%EC%A0%91%EC%86%8D-%EB%B6%88%EA%B0%80%EB%8A%A5-%ED%98%84%EC%83%81-%ED%95%B4%EA%B2%B0-%EB%B0%A9%EB%B2%95-%EC%A0%91%EA%B7%BC-%EA%B6%8C%ED%95%9C)
  - 참고3: [일반적인 오류를 해결하는 유용한 정보들](https://blog.naver.com/islove8587/221970366883)


