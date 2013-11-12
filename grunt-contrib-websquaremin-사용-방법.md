## node.js 및 npm(Node Package Manager) 설치
* http://nodejs.org 참고

## grunt 설치
* http://gruntjs.com/getting-started 참고
```node.js
npm install -g grunt-cli
```

## 프로젝트를 위한 디렉토리 지정 및 이동
* 프로젝트를 위한 임의의 폴더를 생성하거나 기존 폴더로 이동

## package.json 생성
* 위에서 지정한 폴더에서 npm init 을 실행하여 package.json을 생성한다.
* 대화형 형태로 필요한 최소 정보만 입력한다.
```node.js
npm init
```

## grunt-contrib-websquaremin 설치
```node.js
npm install grunt-contrib-websquaremin
```

## ./node_modules/grunt-contrib-websquaremin 이동
* 프로젝트 폴더 하위에 생성된 grunt-contrib-websquaremin 로 이동한다.
* 이후 설명은 이 폴더를 기준으로 한다.

## grunt-contrib-websquaremin 설치 확인
다음 명령을 통해 설치가 정상적으로 되었는지 확인한다.
```grunt
grunt test
```
```grunt
Running "clean:tests" (clean) task
Cleaning "tmp"...OK

Running "websquaremin:compile" (websquaremin) task
Minified 1 xml
```

## 실제 작업
* ./src 에 minify 대상 파일 복사

## grunt 실행
```grunt    
grunt traverse
```

## 결과물 확인
* ./dest 에서 결과물을 확인하다.