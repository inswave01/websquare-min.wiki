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