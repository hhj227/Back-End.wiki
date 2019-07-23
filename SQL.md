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
mysql.server start
brew services start mysql //MySQL을 데몬으로 실행하기
brew services restart mysql
brew services list

#### MySQL 종료
mysql.server stop
brew services stop mysql //데몬으로 실행되는 MySQL 종료하기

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

mysql –uroot  -p
mysql> create database DB이름;

#### Database 사용자 생성과 권한 주기
* Database를 생성했다면, 해당 데이터베이스를 사용하는 계정을 생성해야 합니다.
* 또한, 해당 계정이 데이터베이스를 이용할 수 있는 권한을 줘야 합니다.
* 아래와 같은 명령을 이용해서 사용자 생성과 권한을 줄 수 있습니다.
* db이름 뒤의 * 는 모든 권한을 의미한다.
* @’%’는 어떤 클라이언트에서든 접근 가능하다는 의미이고, @’localhost’는 해당 컴퓨터에서만 접근 가능하다는 의미입니다.
* flush privileges는 DBMS에게 적용을 하라는 의미입니다.
* 해당 명령을 반드시 실행해줘야 합니다.

grant all privileges on db이름.* to 계정이름@'%' identified by ＇암호’;
grant all privileges on db이름.* to 계정이름@'localhost' identified by ＇암호’;
flush privileges;


MySQL 8.0 버전 기준으로 첫번째 동영상 쿼리문은 이게 맞는 것 같습니다.
> CREATE USER 'connectuser'@'%' IDENTIFIED BY 'connect123!@#';
> GRANT ALL ON connectdb.* TO 'connectuser'@'%';
> flush privileges;

#### 생성한 Database에 접속하기

mysql –h호스트명 –uDB계정명 –p 데이터베이스이름
mysql –h127.0.0.1 –uconnectuser –p connectdb [enter]
