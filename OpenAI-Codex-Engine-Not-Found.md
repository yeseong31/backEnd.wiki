## 문제
* 우리 프로젝트는 OpenAI Codex를 이용하여 사용자의 질문에 대한 답변을 구하고 있다.
* 해당 API를 이용하기 위해 Django Project 내에서는 다음과 같이 코드를 구성하고 있다.

  ![image](https://user-images.githubusercontent.com/66625672/155884450-c4438f47-4292-49f6-b788-a59c180ab212.png)

* 하지만 2월 6일 기준으로 해당 코드를 통해 질문과 답변을 받는 과정에 문제가 생겼다.

* 구체적으로는 OpenAI Codex로 질문을 전달하면 **Engine Not Found** 에러와 함께 정상적인 동작이 되지 않는 문제였다.

* [공식 사이트](https://beta.openai.com/overview)를 확인한 결과 GPT-3 모델 이름이 `xxx-001`에서 `code-xxx-001` 또는 `text-xxx-001`로 변경된 것을 알 수 있었는데, 엔진 이름이 바뀌면서 설정 값에 대한 차이가 발생하여 문제가 일어난 것으로 보인다.

* 하지만 OpenAI 측에서는 **엔진 이름의 변경으로 인한 문제는 발생하지 않을 것**임을 명시하고 있기 때문에 문제가 발생하는 정확한 이유를 더 조사할 필요가 있을 것 같다.

  <img width="612" alt="image" src="https://user-images.githubusercontent.com/66625672/155885167-beed9954-72b1-4702-8a21-9365e8fd85ec.png">

## 해결
* 엔진이 어떠한 방식으로 사용되는지 정확히 확인할 수 있는 방법은 공식 사이트의 [Playground](https://beta.openai.com/playground)에서 **View Code** 버튼을 클릭하는 것이다.

  <img width="1280" alt="image" src="https://user-images.githubusercontent.com/66625672/155885359-1bfcc3be-df50-4ff6-8f1b-69798cacd469.png">

* 엔진 이름을 기존에 사용하던 `code-davinchi-001`에서 `text-davinchi-001`로 바꾸고 `response` 내의 속성 값들을 **실수에서 정수로 변경**한 결과, 이전과 같이 질문에 대한 답변을 Django Project 내부로 정상적으로 가져올 수 있었다. 

* 추가적으로 OpenAI 측에서 개발되는 Codex의 엔진 이름은 수시로 변경되고 있기 때문에 어느 정도 인지하고 있어야 한다.
  * 03/23 기준 `text-davinci-002`가 새로 도입된 것을 확인
  * 기존의 엔진 이름은 계속 사용 가능하지만, 공개된 모든 엔진이 결국 **베타 버전**이므로 사용에 주의가 필요함

