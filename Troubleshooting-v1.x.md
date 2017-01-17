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
      'strict-ssl': true,
      .... }
    info npm config
    ….

