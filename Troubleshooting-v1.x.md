# 설치 시 오류
## 현상
회사 내부망처럼 Proxy 내부에서 모듈을 설치(yarn install)할 경우 **UNABLE_TO_VERIFY_LEAF_SIGNATURE** 오류가 발생할 수 있다.
## 해결책
yarn 의 **strict-ssl** 설정을 false로 수정한다.  
아래와 같이 CLI를 통해 간단히 수정하면 좋겠지만 버그가 있는 것으로 알려졌다.
    
    yarn config set strict-ssl false

HOME 디렉토리( ~/ 또는 C:\Users\사용자ID - Windows ) 의 **.yarnrc** 파일( 없는 경우 생성 )에

    strict-ssl false

를 추가

    $ yarn config list  

명령을 통해 설정이 정상 동작하는지 확인

    yarn config v0.17.8
    info yarn config
    { ....
      'strict-ssl': false,
      .... }
    info npm config
    ….

# Grunt Task 실행 오류
## 사전점검
### ssh 접속
Grunt Task 를 실행하는 Client 에서 SSH 서버에 정상 접속되는지 터미널 등을 이용하여 확인한다.

    $ssh guest1@127.0.0.1
    Password:
    Last login: Thu Jan 12 16:53:33 2017 from ::1
    SSH서버:~ guest1$ 

### tar, gzip 명령
리소스 패키징에 사용되는 tar, gzip 명령이 정상 실행되는지 SSH 서버에 접속하여 확인한다.  
해당 명령이 PATH 에 설정되어 있는지 profile 등을 점검한다.

    tar cvf - ./test | gzip -c > test.tar.gz


