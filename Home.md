**Kodeal backEnd** 개발 과정 중 발생한 문제의 해결방안과 개발에 도움이 될 만한 정보를 적는 공간

# 회원가입 시 입력된 데이터의 한글 처리 문제

+ ## 문제
> 사용자의 이름 등 사용자 정보, 질문 및 답변이 데이터베이스에 저장될 때 **한글이 저장되지 않는 문제가 발생하였다.**<br/>
> 한글이 포함된 데이터를 데이터베이스에 저장하는 것을 시도할 때 다음의 에러 문구가 출력되는 것을 확인할 수 있었다.<br/>
> 
>     (1267, "Illegal mix of collations (armscii8_bin,IMPLICIT) and (utf8_general_ci,COERCIBLE) for operation '='")

+ ## 해결
> 데이터베이스 내에 한글이 저장되지 않는 문제로 인해 발생하는 것을 확인했다.<br/>
> 데이터베이스 생성 시 **'조합' 값을 utf8mb4_unicode_ci 또는 utf8mb4_general_ci로 변경**하여<br/>
> 한글 및 이모티콘을 포함하는 문자열 데이터가 데이터베이스에 잘 저장되도록 수정하였다.
>
> ![image](https://user-images.githubusercontent.com/66625672/154971461-c37a2c7b-15b2-4923-a72b-a89526dadf9b.png)


