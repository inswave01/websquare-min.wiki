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
