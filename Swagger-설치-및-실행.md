## Swagger Editor 설치

본 위키는 NodeJS 를 이용하여 Local 에서 swagger-editor 를 구동하는 방법에 대해 기술한다.

### NodeJS
https://nodejs.org/en/ 에서 다운로드하여 설치  
설치완료시 다음과 같은 메시지
~~~~
Node.js was installed at
   /usr/local/bin/node
npm was installed at
   /usr/local/bin/npm
Make sure that /usr/local/bin is in your $PATH.
~~~~

### swagger-editor 실행
http-server 설치 및 swagger-editor 다운로드 및 실행(https://github.com/swagger-api/swagger-editor)
~~~~
npm install -g http-server
https://github.com/swagger-api/swagger-editor/releases/download/v2.10.5/swagger-editor.zip 다운로드
unzip swagger-editor.zip
http-server swagger-editor
~~~~

아래로 접근하여 swagger-editor 를 실행함
~~~~
http://127.0.0.1:8080/
~~~~

### swagger-editor 사용시 주의 사항
- definitions 하위의 model 부터 정의해야 함
- PathVariable 사용시 "_" 사용하지 말것, 파라미터는 카멜케이스 사용할 것.


## Swagger Codegen
- Prerequisites : Java, version 7 or higher

### 설치(Homebrew)
- brew install swagger-codegen

### 설치(Maven)
- https://oss.sonatype.org/content/repositories/releases/io/swagger/swagger-codegen-cli/2.2.1/swagger-codegen-cli-2.2.1.jar 다운로드

### 실행
java -jar swagger-codegen-cli-2.2.1.jar

### YAML
규격서 작성시 YAML 문법을 사용함  참고로 MarkDown 을 사용하는 Apiary 가 있음


## Swagger UI



