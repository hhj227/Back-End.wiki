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
### DML(select, insert, update, delete)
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
as빼도 된다.