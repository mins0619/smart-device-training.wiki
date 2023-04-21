# Node-Red 실습

###  구현 목표
	- Node-Red를 설치할 수 있다.
	- Node-red를 활용하여 슬라이더와 차트를 간단히 사용할 수 있다.


## 실습 1. Node-Red 설치하기

### 1. Node 설치가 되어있는지 확인한다. 
- 설치가 안되어 있다면 ***https://nodejs.org/en*** 해당 링크에서 "18.16.0 version"을 다운로드 한다.
- 만약 설치가 되어있다면 cmd를 실행하고, ```node -v``` 으로 현재 노드의 버전을 확인한다.

### 2. 관리자 모드로 cmd를 실행하고 아래의 명령어를 순서대로 입력하여 Node-Red를 설치한다.
> 1. ```npm install -g --unsafe-perm node-red```
> 2. ```npm install --global --production windows-build-tools```
> 3. ```npm install -g --unsafe-perm node-red-admin```

### 3. 설치가 완료되었다면 ```node-red``` 명령어를 입력하여 실행 확인 후 종료한다.
- Node-Red 폴더가 설치되었는지 확인하기 위함.

### 4. 이제 node-red 의 비밀번호를 설정한다.

#### 1. cmd 에서 ```node-red-admin hash-pw```를 입력하고 비밀번호를 입력한다.
- 비밀번호는 간단하게 설정하였다.
- 비밀번호 입력 후 나오는 Hash를 복사한다.

#### 2. C:\Users\(사용자 이름)\.node-red\settings.js파일을 실행한다.

#### 3. adminAuth를 검색하고 아래 사진과 같이 수정한다.
![image](https://user-images.githubusercontent.com/50876935/233597756-fef94a50-bce8-4765-b5bb-a4ab470dbe7b.png)
- password에 들어있는 hash를 아까 복사한 hash로 바꾸어 넣고 모든 주석을 지운다.

### 5. 다시 cmd를 실행하고 ```node-red```를 입력하여 실행한다.

![1](https://user-images.githubusercontent.com/50876935/233598934-9662ef01-776e-4cf3-bd05-b436be072f48.PNG)

> 잘 저장이 되었다면 위 사진과 같이 [info] Server~~~~ http://127.. 과 같은 주소가 나오는데 이 주소를 실행한다.

### 6. 처음 접속한다면 id에 admin, pw에 아까 설정한 password(hash아님)를 넣고 실행한다.

![2](https://user-images.githubusercontent.com/50876935/233599592-ea27b162-e420-469b-91a9-7fea1b24b3dc.PNG)
> node-red로 잘 들어와 졌다면 성공이다.
