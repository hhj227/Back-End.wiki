#### 데이터베이스와 데이터베이스 관리 시스템
Q> 데이터베이스와 데이터베이스 관리 시스템을 어린이도 알 수 있을 정도로 설명해주세요.

A> 어린이가 가지고 있는 책(정보)들을 데이터베이스라고 한다면, 그 책을 관리해주는 엄마는 데이터베이스 관리 시스템이라고 말할 수 있습니다.

#### 데이터베이스의 기본개념 (정의)
데이터의 집합 (a Set of Data)
여러 응용 시스템(프로그램)들의 통합된 정보들을 저장하여 운영할 수 있는 공용(share) 데이터의 집합
효율적으로 저장, 검색, 갱신할 수 있도록 데이터 집합들끼리 연관시키고 조직화되어야 한다.

#### 데이터베이스의 특성
* 실시간 접근성(Real-time Accessability): 사용자의 요구를 즉시 처리할 수 있다.
* 계속적인 변화(Continuous Evolution): 정확한 값을 유지하려고 삽입·삭제·수정 작업 등을 이용해 데이터를 지속적으로 갱신할 수 있다.
* 동시 공유성(Concurrent Sharing): 사용자마다 서로 다른 목적으로 사용하므로 동시에 여러 사람이 동일한 데이터에 접근하고 이용할 수 있다.
* 내용 참조(Content Reference): 저장한 데이터 레코드의 위치나 주소가 아닌 사용자가 요구하는 데이터의 내용, 즉 데이터 값에 따라 참조할 수 있어야 한다.

#### 데이터베이스 관리 시스템 (Database Management System = DBMS)
**데이터베이스를 관리하는 소프트웨어**
여러 응용 소프트웨어(프로그램) 또는 시스템이 동시에 데이터베이스에 접근하여 사용할 수 있게 한다
필수 3기능
- 정의기능 :  데이터 베이스의 논리적, 물리적 구조를 정의
- 조작기능 : 데이터를 검색, 삭제, 갱신, 삽입, 삭제하는 기능
- 제어기능 :  데이터베이스의 내용 정확성과 안전성을 유지하도록 제어하는 기능
Oracle, SQL Server, MySQL, DB2 등의 상용 또는 공개 DBMS가 있다.
    
#### 데이터베이스 관리 시스템의 장/단점
장점
- 데이터 중복이 최소화
- 데이터의 일관성 및 무결성 유지 
- 데이터 보안 보장
단점
- 운영비가 비싸다
- 백업 및 복구에 대한 관리가 복잡
- 부분적 데이터베이스 손실이 전체 시스템을 정지
          
_실습에서 사용하는 DBMS: MySQL_

#### MySQL 실행(맥)
```
mysql.server start
brew services start mysql //MySQL을 데몬으로 실행하기
brew services restart mysql
brew services list
```
#### MySQL 종료
```
mysql.server stop
brew services stop mysql //데몬으로 실행되는 MySQL 종료하기
```

### SQL(Structured Query Language)
* SQL은 데이터를 보다 쉽게 검색하고 추가, 삭제, 수정 같은 조작을 할 수 있도록 고안된 컴퓨터 언어입니다.
* 관계형 데이터베이스에서 데이터를 조작하고 쿼리하는 표준 수단입니다.
* DML (Data Manipulation Language): 데이터를 조작하기 위해 사용합니다.
* INSERT, UPDATE, DELETE, SELECT 등이 여기에 해당합니다.
* DDL (Data Definition Language): 데이터베이스의 스키마를 정의하거나 조작하기 위해 사용합니다.
* CREATE, DROP, ALTER 등이 여기에 해당합니다.
* DCL (Data Control Language) : 데이터를 제어하는 언어입니다.
* 권한을 관리하고, 테이터의 보안, 무결성 등을 정의합니다.
* GRANT, REVOKE 등이 여기에 해당합니다.

#### Database 생성하기
```
mysql –uroot  -p
mysql> create database DB이름;
```

#### Database 사용자 생성과 권한 주기
* Database를 생성했다면, 해당 데이터베이스를 사용하는 계정을 생성해야 합니다.
* 또한, 해당 계정이 데이터베이스를 이용할 수 있는 권한을 줘야 합니다.
* 아래와 같은 명령을 이용해서 사용자 생성과 권한을 줄 수 있습니다.
* db이름 뒤의 * 는 모든 권한을 의미한다.
* @’%’는 어떤 클라이언트에서든 접근 가능하다는 의미이고, @’localhost’는 해당 컴퓨터에서만 접근 가능하다는 의미입니다.
* flush privileges는 DBMS에게 적용을 하라는 의미입니다.
* 해당 명령을 반드시 실행해줘야 합니다.
```
grant all privileges on db이름.* to 계정이름@'%' identified by ＇암호’;
grant all privileges on db이름.* to 계정이름@'localhost' identified by ＇암호’;
flush privileges;
```

MySQL 8.0 버전 기준으로 첫번째 동영상 쿼리문은 이게 맞는 것 같습니다.
```
> CREATE USER 'connectuser'@'%' IDENTIFIED BY 'connect123!@#';
> GRANT ALL ON connectdb.* TO 'connectuser'@'%';
> flush privileges;
```

#### 생성한 Database에 접속하기
_mysql 바깥에서 명령어 쳐야 한다_
```
mysql –h호스트명 –uDB계정명 –p 데이터베이스이름
mysql –h127.0.0.1 –uconnectuser –p connectdb [enter]
```

#### MySQL 연결끊기
```
quit
exit
```

#### MySQL 버전과 현재 날짜 구하기
```
mysql> SELECT VERSION(), CURRENT_DATE;
```

#### 계산식
```
mysql> SELECT SIN(PI()/4), (4+1)*5;
```

#### 여러 문장을 한 줄에 연속으로 붙여서 실행가능하다.
#### 하나의 SQL은 여러 줄로 입력가능하다.
#### SQL을 입력하는 도중에 취소할 수 있다. cmd+C
#### DBMS에 존재하는 데이터베이스 확인하기
```
mysql> show databases;
```

#### 사용중인 데이터베이스 전환하기
```
mysql> use mydb;
```

### Table
**데이터를 저장하는 공간 테이블(Table)**
* 마이크로소프트의 엑셀(Excel)을 실행하면 표가 나옵니다. 이러한 표에 각종 값을 저장할 수 있습니다.
* 데이터베이스도 엑셀의 표와 유사한 테이블을 가질 수 있습니다.
* 엑셀과 다른 점은 데이터베이스를 생성해도 테이블은 존재하지 않는다는 것입니다.
* 테이블을 사용하려면 테이블을 생성하는 SQL을 사용해야 합니다.
* 그리고, 테이블에 값을 저장하려면 저장하기 위한 SQL을 사용해야 합니다.

#### 테이블(table)의 구성요소
* 테이블 : RDBMS의 기본적 저장구조 한 개 이상의 column과 0개 이상의 row로 구성합니다.
* 열(Column) : 테이블 상에서의 단일 종류의 데이터를 나타냄. 특정 데이터 타입 및 크기를 가지고 있습니다.
* 행(Row) : Column들의 값의 조합. 레코드라고 불림. 기본키(PK)에 의해 구분. 기본키는 중복을 허용하지 않으며 없어서는 안 됩니다.
* Field : Row와 Column의 교차점으로 Field는 데이터를 포함할 수 있고 없을 때는 NULL 값을 가지고 있습니다.

#### 현재 데이터베이스에 존재하는 테이블 목록 확인하기
```
mysql> show tables;
```
#### SQL 연습을 위한 테이블 생성과 값의 저장
examples.sql을 다운로드 합니다.
터미널에서 examples.sql이 있는 폴더로 이동한 후, 다음과 같이 명령을 수행합니다.
명령을 수행한 후 암호를 입력합니다.
```
mysql   -uconnectuser  -p  connectdb   <  examples.sql
mysql –uconnectuser -p  connectdb
mysql> show tables
```

#### 테이블 구조를 확인하기 위한 DESCRIBE 명령
table 구조를 확인하기 위해,  DESCRIBE 명령을 사용할 수 있습니다.
짧게 DESC라고 사용해도 됩니다.
데이터를 조회하거나 조작할때 테이블 구조 꼭 확인하기
```
desc 테이블명;
```
### 데이터 조작어 DML(select, insert, update, delete)
* SELECT – 검색
* INSERT - 등록
* UPDATE - 수정
* DELETE - 삭제

```sql
SELECT(DISTINCT) 칼럼명(ALIAS)
FROM 테이블명;
```
* select: 데이터 나열
* distinct: 중복 제거
* alias: 나타날 이름에 대한 다른 이름 부여
* from: 선택한 컬럼이 있는 테이블을 명시

#### SELECT 구문 예제(특정 컬럼 검색): SELECT 뒤에 컬럼을 콤마(,)로 구별해서 나열
```sql
SELECT * FROM  DEPARTMENT;
select empno, name, job from employee;
```

#### SELECT 구문 예제(컬럼에 Alias부여하기): 컬럼에 대한 ALIAS(별칭)을 부여해서 나타내는 칼럼의 HEADING을 변경할 수 있다.
```sql
select empno as 사번, name as 이름, job as 직업 from employee;
```
as빼도 된다. 다만 alias에 공백이 있을 경우 ''로 감싸주어야 한다.

#### SELECT 구문 예제(컬럼의 합성(Concatenation)): 문자열 결합함수 concat 사용
```sql
SELECT concat( empno, '-', deptno) AS '사번-부서번호' 
FROM employee;
```
#### SELECT 구문 예제(중복행의 제거): 중복되는 행이 출력되는 경우, DISTINCT 키워드로 중복행을 제거
```sql
select distinct deptno from employee;
```

#### SELECT 구문 예제(정렬하기) ORDER BY 절
```sql
SELECT(DISTINCT) 칼럼명(ALIAS) FROM 테이블명 ORDER BY 칼럼이나 표현식 (ASC 또는 DESC)

select empno, name, job from employee order by name;
select empno, name, job from employee order by name desc;
select empno, name, job from employee order by 2 desc; //두번째 칼럼을 기준으로 정렬
```

#### SELECT 구문 예제(특정 행 검색- where절)
```sql
SELECT(DISTINCT) 칼럼명(ALIAS) FROM 테이블명 WHERE 조건식 ORDER BY 칼럼이나 표현식 (ASC 또는 DESC)

select name, hiredate from employee where hiredate < '1981-01-01'; //산술비교 연산자
select name, deptno from employee where deptno = 30; //논리연산자
select name, deptno from employee where deptno in (10, 30); //IN 키워드
select name, job from employee where name like '%A%'; //LIKE 키워드: employee 테이블에서 이름에 'A'가 포함된 사원의 이름(name)과 직업(job)을 출력하시오.
```
LIKE 키워드
* 와일드 카드를 사용하여 특정 문자를 포함한 값에 대한 조건을 처리
* % 는 0에서부터 여러 개의 문자열을 나타냄
* _ 는 단 하나의 문자를 나타내는 와일드 카드

#### SELECT 구문 예제(함수의 사용): UCASE, UPPER, LCASE, LOWER, substring, LPAD, RPAD, TRIM, LTRIM, RTRIM, ABS(x), MOD(n,m) %
FROM이 없으면 테이블에서 조회하는거 아님
```sql
mysql> SELECT UPPER('SEoul'), UCASE('seOUL');
 +-----------------+-----------------+
  | UPPER('SEoul') | UCASE('seOUL') |
  +-----------------+-----------------+
  | SEOUL            | SEOUL            |
  +-----------------+-----------------+

mysql> SELECT LOWER('SEoul'), LCASE('seOUL');
 +-----------------+-----------------+
  | LOWER('SEoul') | LCASE('seOUL') |
  +-----------------+-----------------+
  | seoul              | seoul             |
  +-----------------+-----------------+

mysql> SELECT SUBSTRING('Happy Day',3,2);
  +-----------------+-----------------+
  | SUBSTRING('Happy Day',3,2)      |
  +-----------------+-----------------+
  | pp                                       |
  +-----------------+-----------------+

mysql> SELECT LPAD('hi',5,'?'),LPAD('joe',7,'*');
  +------------------+-------------------+
  | LPAD('hi',5,'?')    | LPAD('joe',7,'*')   |
  +------------------+-------------------+
  | ???hi               |           ****joe    |
  +------------------+-------------------+

mysql> SELECT LTRIM(' hello '), RTRIM(' hello ');
+-------------------------------------+
| LTRIM(' hello ') | RTRIM(' hello ')  |
+-------------------------------------+
| 'hello '            | '  hello‘            |
+-------------------------------------+

mysql> SELECT TRIM(' hi '),TRIM(BOTH 'x' FROM 'xxxhixxx');
+----------------+-----------------------------------+
| TRIM(' hi ')     | TRIM(BOTH 'x' FROM 'xxxhixxx') |
+----------------+-----------------------------------+
| hi                 | hi                                       |
+----------------+-----------------------------------+

mysql> SELECT ABS(2), ABS(-2);
+-----------+------------+ 
| ABS(2)     | ABS(-2)    | 
+-----------+------------+ 
| 2            | 2             | 
+-----------+------------+

mysql> SELECT MOD(234,10), 253 % 7, MOD(29,9);
+----------------+------------+-------------+ 
| MOD(234,10)  | 253 % 7   | MOD(29,9) | 
+----------------+------------+-------------+ 
|      4.             |       1      |      2         | 
+----------------+------------+-------------+
```

**SELECT 구문(함수의 사용)**
* FLOOR(x) : x보다 크지 않은 가장 큰 정수를 반환합니다. BIGINT로 자동 변환합니다.
* CEILING(x) : x보다 작지 않은 가장 작은 정수를 반환합니다.
* ROUND(x) : x에 가장 근접한 정수를 반환합니다.
* POW(x,y) POWER(x,y) : x의 y 제곱 승을 반환합니다.
* GREATEST(x,y,...) : 가장 큰 값을 반환합니다.
* LEAST(x,y,...) : 가장 작은 값을 반환합니다.
* CURDATE(),CURRENT_DATE : 오늘 날짜를 YYYY-MM-DD나 YYYYMMDD 형식으로 반환합니다.
* CURTIME(), CURRENT_TIME : 현재 시각을 HH:MM:SS나 HHMMSS 형식으로 반환합니다.
* NOW(), SYSDATE() , CURRENT_TIMESTAMP : 오늘 현시각을 YYYY-MM-DD HH:MM:SS나 YYYYMMDDHHMMSS 형식으로 반환합니다. 
* DATE_FORMAT(date,format) : 입력된 date를 format 형식으로 반환합니다.
* PERIOD_DIFF(p1,p2) : YYMM이나 YYYYMM으로 표기되는 p1과 p2의 차이 개월을 반환합니다.

#### SELECT 구문(CAST 형변환): CAST, CONVERT
```sql
mysql> select cast(now() as date);
+---------------------+
| cast(now() as date) |
+---------------------+
| 2003-09-25          |
+---------------------+
1 row in set (0.00 sec)

mysql> select cast(1-2 as unsigned);
+----------------------------+
|   cast(1-2 as unsigned)    |
+----------------------------+
|  18446744073709551615 |
+----------------------------+
```

#### SELECT 구문(그룹함수)
```sql
SELECT AVG(salary) , SUM(salary)
FROM employee
WHERE deptno = 30;
```

#### SELECT 구문 예제(그룹함수와 groupby 절) 
```sql
SELECT deptno, AVG(salary) , SUM(salary)

FROM employee

group by deptno;
```

#### 데이터 입력 (INSERT문)
```sql
INSERT INTO 테이블명(필드1, 필드2, 필드3, 필드4, … ) 
        VALUES ( 필드1의 값, 필드2의 값, 필드3의 값, 필드4의 값, … )

INSERT INTO 테이블명
        VALUES ( 필드1의 값, 필드2의 값, 필드3의 값, 필드4의 값, … )

insert into ROLE (role_id, description) values ( 200, 'CEO');
```
* 필드명을 지정해주는 방식은 디폴트 값이 세팅되는 필드는 생력할 수 있습니다.
* 필드명을 지정해주는 방식은  추 후, 필드가 추가/변경/수정 되는 변경에 유연하게 대처 가능합니다.
* 필드명을 생략했을 경우에는 모든 필드 값을 반드시 입력해야 합니다.

#### 데이터 수정(UPDATE문)
_where절을 안줄 경우 모든 데이터가 수정되니 조심해야 합니다._
```sql
 UPDATE  테이블명
        SET  필드1=필드1의값, 필드2=필드2의값, 필드3=필드3의값, …
   WHERE  조건식

update ROLE

set description = 'CTO'

where role_id = 200;
```

#### 데이터 삭제(DELETE문)
_조건식을 주지 않으면 전체 로우가 영향을 미치니 조심해서 사용하도록 합니다._
```sql
 DELETE
      FROM  테이블명
WHERE  조건식

delete from ROLE where role_id = 200;
```

QUIZ>사원의 이름과 그 사원이 속한 부서명을 구하려면 어떻게 해야할까요?
이 경우엔 EMPLOYEE 테이블과 DEPARTMENT 테이블을 조인(Join)해야 합니다. 
select문과 join에 대해 알아보세요.
ANSWER>
```sql
SELECT E.NAME 이름, D.NAME 부서명 FROM EMPLOYEE E, DEPARTMENT D WHERE E.DEPTNO=D.DEPTNO;
```

### 데이터 정의어 DDL(create, drop)
* create table
* alter table
* drop table

#### 테이블 생성
* 데이터 형 외에도 속성값의 빈 값 허용 여부는 NULL 또는 NOT NULL로 설정
* DEFAULT 키워드와 함께 입력하지 않았을 때의 초기값을 지정
* 입력하지 않고 자동으로 1씩 증가하는 번호를 위한 AUTO_INCREMENT
```sql
create table 테이블명( 
          필드명1 타입 [NULL | NOT NULL][DEFAULT ][AUTO_INCREMENT], 
          필드명2 타입 [NULL | NOT NULL][DEFAULT ][AUTO_INCREMENT], 
          필드명3 타입 [NULL | NOT NULL][DEFAULT ][AUTO_INCREMENT], 
          ........... 
          PRIMARY KEY(필드명) 
          );

CREATE TABLE EMPLOYEE2(   
            empno      INTEGER NOT NULL PRIMARY KEY,  
           name       VARCHAR(10),   
           job        VARCHAR(9),   
           boss       INTEGER,   
           hiredate   VARCHAR(12),   
           salary     DECIMAL(7, 2),   
           comm       DECIMAL(7, 2),   
          deptno     INTEGER);
```

#### 테이블 수정 (컬럼 추가 / 삭제)
```sql
alter table 테이블명
          add  필드명 타입 [NULL | NOT NULL][DEFAULT ][AUTO_INCREMENT];

alter table 테이블명
         drop  필드명;

alter table EMPLOYEE2
add birthdate varchar(12);


alter table EMPLOYEE2

drop birthdate;​

alter table  테이블명
     change  필드명  새필드명 타입 [NULL | NOT NULL][DEFAULT ][AUTO_INCREMENT];

alter table EMPLOYEE2

change deptno dept_no int(11);
```

#### 테이블 이름 변경
```sql
alter table  테이블명 rename 변경이름

alter table EMPLOYEE2

rename EMPLOYEE3;
```

#### 테이블 삭제하기
```sql
drop table 테이블이름;

drop table EMPLOYEE2;
```

QUIZ> 칼럼의 길이가 10인데, 해당 칼럼에 값이 저장되어 있습니다.  이 때 칼럼의 길이를 5로 바꾼다면 어떤 일이 벌어질까요?
문자열을 저장하는 데이터 타입인 CHAR와 VARCHAR 차이점에 대해 알아보고 어떤 상황에서 CHAR 또는 VARCHAR 를 선택하는 것이 효율적인지 생각해봅시다.
문자열 데이터 타입에는 문자셋을 지정할 수 있습니다. 문자셋에 따라 해당 필드가 차지하는 공간 크기를 한번 계산해보자. (예: VARCHAR(10) CHARACTER SET UTF8; 은 몇 Byte 크기를 차지할까요? ASCII 일때는 또 몇 Byte 크기를 가질까요?
ANSWER> 
1. 오류가 발생하면서 해당 쿼리는 취소된다.
2. char는 어떤 문자열이 들어와도 지정한 크기만큼 메모리가 할당된다. (c에서 배열과 비슷) varchar는 들어온 문자열의 길이를 계산해 그 크기만큼 메모리가 할당된다. (java에서 arraylist와 비슷) char는 길이 연산을 할 필요가 없는 항상 일정한 길이의 문자열을 처리할 때 즉, 길이를 구하는 연산을 안해도 되는 문자열을 처리할 때 좋고 varchar는 길이가 다양한 문자열을 받을 때 즉, 길이를 구하는 연산은 하지만 메모리 공간을 덜 차지 하게 할 수 있을 때 좋다.
3. utf-8은 mysql에서 최대 3byte 이므로 총 30byte를 차지하고 ASCII는 1byte이므로 총 10byte를 차지한다.
틀린 거 지적해주시면 감사하겠습니다~