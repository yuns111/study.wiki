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

### Commons DBCP 속성 설정
Commons DBCP의 속성은 BasicDataSource Class를 통해 설정할 수 있다.
BasicDataSource는 다양한 Datasource중에 apache Commons DBCP에서 제공하는 라이브러리다.

(DataSource중 SimpleDriverDataSource는 connection pool을 지원하지 않는 jdbc 이다.)

BasicDataSource 의 속성을 몇가지 살펴보면,

-InitialSize : BasicDataSource 클래스 생성 후 최초로 getConnection() 메서드 호출시 커넥션 풀에 채워넣을 커넥션 갯수

-maxTotal : 동시에 사용할 수 있는 최대 커넥션 개수(Commons DBCP 1.x => maxActive) (default: 8)

-maxWaitMillis : 커넥션 풀 안의 커넥션이 고갈됐을때 커넥션 반납을 대기하는 시간(Commons DBCP 1.x => maxWait)

-maxIdle : 커넥션 풀에 반납할 때 최대로 유지될 수 있는 커넥션 개수 (default: 8)

-minIdle : 최소한으로 유지할 커넥션 개수 (default: 8)

-testOnBorrow : 커넥션 풀에서 커넥션을 얻어올때 테스트 실행(default : true)

-testOnReturn : 커넥션 풀로 커넥션을 반환할 때 테스트 실행(default : false)

-validationQuery : 커넥션 유효성 검사용 테스트 쿼리

(출처 : http://d2.naver.com/helloworld/5102792)