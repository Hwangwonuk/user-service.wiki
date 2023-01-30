# 개요
앞선 강의에서 매번 인스턴스를 달리해서 실행할 때 마다 포트번호를 달리 지정하여 실행하는것은 매우 불편한 작업이다.   
Spring Boot에서는 그러한 작업을 간단하게 할 수 있도록 지원한다.   
그 방법에 대해 알아보자.   
   
## application.yml 설정 변경하기(랜덤포트 사용)   
- server.port의 value를 0으로 수정하면 랜덤으로 포트가 지정되도록 설정된다.   
   
- 실행결과   
![image](https://user-images.githubusercontent.com/86584999/215402258-81b6da87-ad9e-46dc-a159-bfb598784d40.png)   
   
- Intellij IDEA 내부 터미널에서 명령어 사용하기   
`mvn spring-boot:run`   
기존의 -D 옵션을 활용한 포트번호 설정을 하지않아도 실행된다.   
   
## Eureka 대시보드 확인   
- **정작 대시보드에는 표시되는 인스턴스는 하나로 노출된다?**     
![image](https://user-images.githubusercontent.com/86584999/215402700-ab85f9c5-25b7-40b3-8daf-e392dfabbb8c.png)    
이러한 현상은 표시되는 이름의 형식 때문이다.   
129.168.0.188 현재 작동중인 host IP adress, user-service 실행중인 서비스 이름, 0 포트번호   
즉, 동적으로 할당된 포트가 아니라 application.yml에 설정된 포트번호로 표시하고 있다.   
이 방법으로 몇번이고 랜덤 포트로 서비스를 실행하여도 **Eureka 대시보드에는 하나만 표시**되게된다.   
따라서 추가적인 설정이 필요하다.   
   
## application.yml의 eureka설정 변경하기     
<img width="764" alt="image" src="https://user-images.githubusercontent.com/86584999/215403802-00d3e88b-227b-404d-8ce7-352fbe7e1e9d.png">   
   
- 실행결과   
![image](https://user-images.githubusercontent.com/86584999/215403906-471377ac-76a5-4979-b231-e5a9da90a4b9.png)   
해당 화면의 인스턴스에 마우스 커버를 올리면 좌측 하단에 포트번호가 노출된다. (모두 다른것을 확인)   
![image](https://user-images.githubusercontent.com/86584999/215404022-59c06dd0-2564-4639-8046-d142a25b0d7e.png)   
   
# 정리
이런 방식으로 계속 스케일링 작업을 하기 위해서 User Service를 실행할 때마다 자동으로 포트가 부여되며   
사용자들한테 인식할 수 없는 상태에서 여러개의 인스턴스가 만들어지고, 각각의 인스턴스는 Eureka 서버에 등록된다.   
즉, Discovery Service에 잘 등록되고 라우팅 서비스와 게이트웨이에 의해서 필요한 작업을 호출할 수 있는 상태로   
부하분산 Load Balancing 까지 쉽게 구현할 수 있다는게 Spring Boot와 Spring Cloud의 장점이다.   





