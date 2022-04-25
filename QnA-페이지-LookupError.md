## 문제

- OpenAI Codex에게 한글로 구성된 질문을 입력으로 전달할 때 다음과 같은 오류 문구가 출력되었다.

  ```
  LookupError at /home/qna_main/
  **********************************************************************
    Resource [93mpunkt[0m not found.
    Please use the NLTK Downloader to obtain the resource:

    [31m>>> import nltk
    >>> nltk.download('punkt')
    [0m
    For more information see: https://www.nltk.org/data.html

    Attempted to load [93mtokenizers/punkt/PY3/english.pickle[0m

    Searched in:
      - '/root/nltk_data'
      - '/usr/nltk_data'
      - '/usr/share/nltk_data'
      - '/usr/lib/nltk_data'
      - '/usr/share/nltk_data'
      - '/usr/local/share/nltk_data'
      - '/usr/lib/nltk_data'
      - '/usr/local/lib/nltk_data'
      - ''
  ```

## 해결
- 위 에러 문구에 따라 다음의 문장을 Python Console창에 입력하여 필요한 패키지를 설치하는 것으로 문제를 해결했다.

  ```python
  import nltk
  nltk.download('punkt')
  ```