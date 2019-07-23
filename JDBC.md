JAVA언어를 이용해서 DBMS로 부터 정보를 조회

JDBC 개요
JDBC(Java Database Connectivity)의 정의
- 자바를 이용한 데이터베이스 접속과 SQL 문장의 실행, 그리고 실행 결과로 얻어진 데이터의 핸들링을 제공하는 방법과 절차에 관한 규약
- 자바 프로그램 내에서 SQL문을 실행하기 위한 자바 API
- SQL과 프로그래밍 언어의 통합 접근 중 한 형태
JAVA는 표준 인터페이스인 JDBC API를 제공
데이터베이스 벤더, 또는 기타 써드파티에서는 JDBC 인터페이스를 구현한 드라이버(driver)를 제공한다.

JDBC 프로그래밍을 한 이후에는 객체를 반드시 닫아줘야 한다. 클라이언트 접속 수에 한계가 있으므로. 

**JDBC를 이용한 프로그래밍 방법**
1. import java.sql.*;
2. 드라이버를 로드 한다.
3. Connection 객체를 생성한다.
4. Statement 객체를 생성 및 질의 수행
5. SQL문에 결과물이 있다면 ResultSet 객체를 생성한다. (ResultSet에서 레코드 하나씩 가져온다)
6. 모든 객체를 닫는다.

#### JDBC 클래스의 생성관계
DriverManager -> connection -> statement -> ResultSet
1. DriverManager를 이용해서 Connetion 인스턴스를 얻는다
2. Connection을 통해서 Statement를 얻는다.
3. Statement를 이용해 ResultSet을 얻는다.
_닫을때는 반대로 닫아준다._

이것을 spring을 사용해서 편하게 코딩할것임

Eclipse - Source - Override/Implement Methods

QUIZ> JDBC를 이용해서 입력/수정/삭제/조회 메소드를 만들다 보면, 반복적인 코드가 많다는 것을 알 수 있습니다.반복되는 부분을 별도의 메서드나 클래스로 추출한다면 어떤 부분의 중복을 제거할수 있을까요?
 JDK7부터 추가된 try-with-resource 구문을 이용한다면 예제 코드 중 어떤 부분을 줄일 수 있을까요? 
ANSWER> 