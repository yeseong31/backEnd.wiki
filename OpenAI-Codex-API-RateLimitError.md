## 문제

* Django 프로젝트를 실행한 뒤 Codex에게 질문을 입력으로 주었는데 다음의 에러 문구가 출력되었다.

  ```
  openai.error.RateLimitError: you exceeded your current quota, please check your plan and billing details
  ```

  <img width="500" alt="image" src="https://user-images.githubusercontent.com/66625672/161547647-39121e1b-0928-41a5-8305-8f4dc262427a.png">

* 지금까지 OpenAI Codex를 사용하는 과정에서 발생한 [에러](https://github.com/yeseong31/backEnd/wiki/OpenAI-Codex-Engine-Not-Found)들은 사용 방법이나 Secret Key의 잘못된 사용 때문이었지만, 이번 에러는 API 사용에 대한 권한이 만료되어 발생한 문제로 보였다.

* 해당 계정으로 [OpenAI API](https://beta.openai.com/overview)의 [Playground](https://beta.openai.com/playground)에 접속하여 테스트 해 봤지만, Django 프로젝트와 마찬가지로 계정 사용 만료 문구가 출력되었다.

  <img width="700" alt="image" src="https://user-images.githubusercontent.com/66625672/161546654-82b050c8-371a-46b8-bc07-de319594238f.png">

* API 사용에 따른 요금을 확인한 결과, 아직 사용 가능한 요금이 많이 남아 있었지만 **Grant 1** 항목을 확인해 보면 권한이 4월 1일자로 이미 만료되었음을 알 수 있었다.

  <img width="700" alt="image" src="https://user-images.githubusercontent.com/66625672/161547052-972ec427-7bed-4438-9964-2c280b120c0a.png">

* 확인 결과, API를 이용하여 30만 토큰을 사용하거나 계정 생성으로부터 3개월이 지나면 자동으로 권한이 만료된다고 나와 있었다.

  <img width="500" alt="image" src="https://user-images.githubusercontent.com/66625672/161552110-f6c15090-51bb-4be0-b120-950dce165d1e.png">


* 무료 평가판에 대한 사용일이 만료되어 발생한 문제라는 생각이 들어 유료 결제를 시도했지만, 우리나라에서는 아직 결제가 불가능했다.

  <img width="500" alt="image" src="https://user-images.githubusercontent.com/66625672/161549218-bf5e0002-7e61-4dd6-aa5e-62072d2744a9.png">

## 해결

* 결국 다른 팀원의 계정으로 회원가입을 진행하여 API Codex Key를 새롭게 사용하여 문제를 해결하였다.

* 하지만 이 계정 역시 3개월이라는 제약이 있기 때문에 근본적인 해결책이 되지 못한다. 제대로 된 서비스를 위해서는 무료 평가판이 아닌 결제를 통한 유료판을 사용해야 하는데, 아직 국내에서는 정상적인 결제가 불가능하므로 다른 대안이 있는지 확인할 필요가 있어 보인다.