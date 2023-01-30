# User Service - 등록
User Service 인스턴스를 여러개 실행하여 Eureka 서버에 등록해보자.   

## 1. intelliJ IDEA를 활용하여 인스턴스 여러개 실행.   
- **서비스를 실행함에 있어서 Eureka Server를 먼저 실행하여야한다.**(Eureka 서버에 서비스가 등록되어야함)   
참고) 터미널의 경로는 해당 프로젝트의 내부에서 ls 명령어를 실행하였을 때 src, pom.xml이 있는 경로여야한다.   
- 일반적으로 실행버튼을 활용하여 인스턴스를 실행하고, 추가적으로 Edit Configurations 활용하여 인스턴스 2개 실행   
![image](https://user-images.githubusercontent.com/86584999/215391150-fa6c0ab0-af31-45da-9981-43b757021b4d.png)   
   
- 실행결과 intelliJ IDEA   
![image](https://user-images.githubusercontent.com/86584999/215397348-90c3db9e-2bf6-469a-b1a7-470f2b71af82.png)   
   
- Eureka서버에 실행된결과 Dashboard  
![image](https://user-images.githubusercontent.com/86584999/215397605-af0f4511-54e4-4241-99bb-451e7c30a1c9.png)   
   
- IntelliJ의 터미널을 활용하여 인스턴스 실행해보기.   
-D 옵션을 활용하여 포트번호를 지정한다.   
![image](https://user-images.githubusercontent.com/86584999/215397751-f73bc23f-d813-4869-b905-6784c6aecefe.png)   
   
- 실행결과 Eureka Dashboard   
![image](https://user-images.githubusercontent.com/86584999/215397780-abc4f026-3f60-4046-bdb5-3cff29b386b7.png)    
   
## 2. Mac의 터미널을 이용하여 인스턴스 실행   
- 터미널에서 mvn clen, compile로 새롭게 생성   
   
`mvn clean` 명령어 실행   
`mvn compile package` 명령어 실행   
   
- 실행결과   
<img width="723" alt="image" src="https://user-images.githubusercontent.com/86584999/215398672-3d94e0cb-20d5-4cb8-acfb-9c9be1effecd.png">   
   
- 파일경로에서 ls 명령어 실행하여 target directory 생성확인.   
<img width="633" alt="image" src="https://user-images.githubusercontent.com/86584999/215398784-e28f6347-df6f-4ebd-b015-1584dcb30ce0.png">  
- target 내부에 생성된 파일 확인. 0.0.1-SNAPSHOT.jar   
<img width="710" alt="image" src="https://user-images.githubusercontent.com/86584999/215398843-72e3d0e1-2b4c-47a5-886d-0586a53daa98.png">   
   
`java -jar -Dserver.port=9004 ./target/user-service-0.0.1-SNAPSHOT.jar` 명령어 실행   
   
- 실행결과 확인   
<img width="1523" alt="image" src="https://user-images.githubusercontent.com/86584999/215399072-15016ca7-48c0-4b15-b14f-00c1f1b76c39.png">   
![image](https://user-images.githubusercontent.com/86584999/215399197-3552422d-c6de-4838-9176-d6a0584a3ca3.png)   

## 정리
이렇게 하나의 서비스를 만들고 각각 유저 서비스를 네가지 방법으로 기동시켜 보았다.   
매번 실행할 때 마다 포트번호를 부여하는것은 간단한 작업은 아니다.   
**그래서 Spring Boot에서는 이러한 포트작업을 간단하게 하기위한 방법이 있다. 다음 강의에서 알아보자.**
 





