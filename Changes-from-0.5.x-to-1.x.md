# 변경사항
## Package Manager 교체
기존 npm 에서 Offline Mode 등 장점이 많은 [Yarn](https://yarnpkg.com)으로 교체
## 모듈 종속성 정리
* 최초 구현 후 많은 시간이 경과하여 사용하고 있는 모듈의 버전을 업그레이드
* dependencies, devDependencies, peerDependencies 로 분리되어 있던 종속성을 통합
* global 하게 참조하던 grunt 를 project scope 으로 전환
* **buffer** 3rd party 라이브러리 대신 node 기본 라이브러리 사용
* ssh 및 sftp 사용을 위해 **ssh2** 모듈 추가
  * node 최소 버전을 기존 0.8.0 에서 0.10.0 로 올림
  * 최신 LTS 버전을 권장함
* 이밖에 pack/unpack 을 위해 **tar-fs** 모듈 사용

# 기능 추가
## 배경
* HP-UX 와 같이 Node 환경을 구축하기 어려운 상황 하에 별도의 장비에서 리소스를 가져와 Minify 등 기존 작업을 수행 후 본 장비로 리소스를 업로드해야 함
* 본 장비와 websquare-min 수행 장비는 ssh 또는 sftp 로 통신하여야 함

## Task 추가
* tasks/ssh.js 와 Gruntfile.js 에 **pull** 과 **push** Task 를 추가함

## Gruntfile.js
* **transfer** Task 를 수행함으로써 pull, traverse(기존 minify 작업), push 를 순차적으로 수행  

    grunt.registerTask('transfer', ['pull:test', 'traverse', 'push:test']);

* pull 설정
  * host
    * ssh 접속할 host
    * 예 : '192.168.1.105'
  * port
    * 사용할 port
    * 예 : 22
  * username 
    * login ID
    * 예 : 'guest1'
  * password
    * 비밀번호
    * privateKey 를 이용하는 방법은 **[ssh2](https://github.com/mscdex/ssh2)** Examples 를 참고한다.
    * 예 : 'pass'
  * compression
    * gzip 압축 level
    * 속성이 없는 경우, 단순히 tar 로 전송됨
    * 예 : 6
  * remotePath
    * local(websquare-min 을 수행) 서버로 가져올 본 서버의 디렉토리
    * 해당 path 를 기준으로 tar 및 gzip 을 통해 하위 디렉토리를 포함한 전체를 가져온다.
    * 예 : './Samples'
  * localPath
    * 리모트 서버에서 가져온 리소스(디렉토리)를 위치시킬 경로
    * 예 : './src'
* push 설정
  * host
    * pull 설정과 동일
  * port
    * pull 설정과 동일
  * username 
    * pull 설정과 동일
  * password
    * pull 설정과 동일
  * compression
    * pull 설정과 동일
  * fileName
    * 전송할 파일명
    * 확장자를 제거한 채로 입력
    * 압축을 하지 않은 경우, **.tar** 로 압축한 경우, **.tar.gz** 으로 확장자가 자동으로 붙음
    * 예 : 'websquaremin'
  * remotePath
    * 작업 후 패키징한 파일을 업로드할 본 서버의 경로
    * 예 : './Samples_Dest'
  * localPath
    * 패키징과 압축을 수행할 로컬 경로(Minify 작업 등의 결과물 위치)
    * 예 : './dest/Samples'
  * unpack
    * remotePath 로 패키징 파일을 업로드 한 후 패키징 해체 여부
    * 예 : true
  * removeTarball
    * remotePath 로 패키징 파일을 업로드 한 후 제거 여부
    * 리모트 서버에 업로드한 파일을 unpack 한 후 해당 tar(또는 tar.gz) 파일을 제거
    * 예 : true

## Unix/Linux 명령 간단 설명
플랫폼 별로 옵션이 상이할 수 있음으로 각 사이트에 맞춰 수정이 필요할 수 있다.  
일반적인 명령으로 참조한다.  
제가 잘 몰라서..틀린 부분이 있으면 수정 또는 코멘트 부탁드립니다.

### pack
모든 작업을 ( 리모트 서버에 ) 물리적인 파일 생성없이 스트림으로만 한다.

   `tar cf - ./test 2>/dev/null | gzip -6c 2>/dev/null`

* tar  
  * c : tar 를 생성한다.  
  * f : 강제 옵션. 기존에 있는 경우에도 생성한다.  
* ./test  
  * 패키징하고 싶은 디렉토리
  * 아래처럼 해당 디렉토리로 이동 후 패키징해도 동일함. 단, 서버에서 보안상 `;` 삽입을 금지했는지 확인 필요

    `cd ./test; tar cf - ./* 2>/dev/null | gzip -6c 2>/dev/null`

* **-**  
Standard Out  
* 2  
  * Standard Error 를 의미  
  * `STDIN = 0, STDOUT = 1, STDERR = 2`  
  * 에러메시지는 패키징 되지 않도록 **/dev/null** 로 redirect(`>`) 시킨다.  
  * **/dev/null** 는 특수파일로 출력을 쓰레기처럼 버릴 수 있습니다.  
* |  
  * 파이프 입니다.
  * 앞의 명령이 수행한 스트림을 뒤로 넘깁니다.  
* gzip  
  * - : Standard In. 앞의 tar 스트림을 입력으로 사용합니다.  
  * 6 : 압축 속도. 1-9 까지 입력 가능. 숫자가 작을수록 속도는 빠르고 압축률은 낮다. 숫자가 클수록 반대이다.  
  * c : Standard Out. 이 출력이 ssh 로 접속한 클라이언트에 스트림을 출력한다.

### unpack
* gzip  
  * d : decompress. 압축 해제.  
* tar  
  * x : extract. 풀어라.  
