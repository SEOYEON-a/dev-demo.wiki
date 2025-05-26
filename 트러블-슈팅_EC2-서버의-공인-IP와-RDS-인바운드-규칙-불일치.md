## EC2 서버의 공인 IP와 RDS 인바운드 규칙 불일치
#### 1. 문제 발생
Jenkins에서 빌드 후 Mysql을 확인해봤는데 테이블 생성이 안되었다.
aws ec2 인스턴스 연결성 검사에서 인스턴스 연결성 검사 실패가 떠서 시스템 로그부터 보았다. 
aws 공식 문서에 있는 에러를 찾아보았으나 관련된 에러가 보이지 않았고 구글 검색도 시도했지만 찾을 수가 없었다.
이후, Spring boot에서의 배포도 되지 않아서 찾아보니 Spring Boot가 RDS Mysql에 연결 자체가 안되어있었고 원인을 타고 올라가보니
RDS 보안 그룹에서 EC2의 퍼블릭 IP가 특정 IP주소로 되어있어서 다른 IP 주소로는 접근이 안되었고 배포도 되지 않고 db연결도 되지 않았던 것이었다.


![문제 발생](https://github.com/user-attachments/assets/26cf6851-3ab7-4e7d-bdeb-7a10da09e195)
![문제 해결](https://github.com/user-attachments/assets/319b53ec-8d68-4248-b05b-0b7fa05432cb)
![문제 해결](https://github.com/user-attachments/assets/6f1716aa-61f4-4304-8ce0-9a0ed4eed48a)
![문제 발생](https://github.com/user-attachments/assets/cfdcaa86-aca4-43e1-9a62-2aa9e772de85)
![문제 발생](https://github.com/user-attachments/assets/25f42a4c-4953-463a-84f7-713e1b232852)

<br>

#### 2. 문제 해결
![문제 해결](https://github.com/user-attachments/assets/c3c16f80-ef64-4c24-911b-e52d13b6cd2f)
![문제 해결](https://github.com/user-attachments/assets/f3ebd848-af6a-4970-98d2-9750c756517b)
![문제 해결](https://github.com/user-attachments/assets/319b53ec-8d68-4248-b05b-0b7fa05432cb)
![문제 해결](https://github.com/user-attachments/assets/6f1716aa-61f4-4304-8ce0-9a0ed4eed48a)
