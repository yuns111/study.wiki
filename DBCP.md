## JDBC(Java Data Base Connectivity)
DB와 연결하기 위한 자바 인터페이스

### JDBC의 프로세스
1. Connection 객체 생성
2. PreparedStatement / Statement 객체 생성 및 쿼리 실행
3. ResultSet을 통한 결과 집합 확인
4. Connection, Statement, ResultSet 등 생성한 객체 close

(참고 : http://soul0.tistory.com/286)

따라서 한번 DB에 데이터를 가져오기 위해서는 연걸 - 쿼리실행 - 연결해제의 과정을 거쳐야 한다.
연결과 해제의 과정을 매번 반복하게 된다면 귀찮을 뿐만 아니라, 자원의 낭비라고 생각된다. 
따라서 이 반복적인 작업을 줄이고 connection을 가지고 있는 pool을 만들어 효율적으로 관리하자는 것이 DBCP이다.

## DBCP(Data Base Connection Pool)
DB와 connection을 맺고 있는 객체를 관리하기 위한 커넥션 풀
오픈소스 라이브러리인 Commons DBCP, Tomcat-JDBC, BoneCP등이 있지만 여기선 아파치의 Commons DBCP를 살펴보자

### Commons DBCP 커넥션의 저장 구조

![](http://d2.naver.com/content/images/2015/10/helloworld-201508-CommonsDBCP-------1.png)

(출처 : http://d2.naver.com/helloworld/5102792)
