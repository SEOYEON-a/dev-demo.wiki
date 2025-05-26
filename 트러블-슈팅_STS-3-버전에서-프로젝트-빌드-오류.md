## STS 3 버전에서 프로젝트 빌드 에러
#### 1. 문제 발생
```
Errors occurred during the build.
Errors running builder 'Java Builder' on project 'demo'.
For input string: "H" under radix 16 
```
pom.xml에 계속 빨간 줄이 뜨고 버전이 안맞는다고 에러가 떠서 보니까 Git 저장소에는 sts3버전에서 만든 프로젝트가 올라가 있고 Jenkins는 예전 저장소를 클론해서 빌드하려고 하는 과정에서 에러가 난 거였다. 

<br>

#### 2. 문제 해결
sts4 설치 후 프로젝트 새로 생성해서 Git 재연동하니 해결

![문제 발생 1](https://github.com/user-attachments/assets/f6b14cf1-a092-446d-acae-e9c54f36d816)
![문제 발생 2](https://github.com/user-attachments/assets/9382f0b4-f5ae-42d2-a9af-3e9b3d85c6fd)
