**Kodeal backEnd** 개발 과정 중 발생한 문제의 해결방안과 개발에 도움이 될 만한 정보를 적는 공간

# 회원가입 시 입력된 데이터의 한글 처리 문제

+ 문제
> 사용자의 이름 등 사용자 정보, 질문 및 답변이 데이터베이스에 저장될 때 **한글이 저장되지 않는 문제가 발생하였다.**<br/>
> 한글이 포함된 데이터를 데이터베이스에 저장하는 것을 시도할 때 다음의 에러 문구가 출력되는 것을 확인할 수 있었다.<br/>
> 
>     '''
>     (1267, "Illegal mix of collations (armscii8_bin,IMPLICIT) and (utf8_general_ci,COERCIBLE) for operation '='")
>     '''
