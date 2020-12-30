
DB

https://itprogramming119.tistory.com/entry/%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EC%84%B8%ED%8C%85-Oracle-SQL-Developer-%EC%84%A4%EC%B9%98-%EB%B0%A9%EB%B2%95
(sql developer 다운)


http://www.oracle.com

products

softwoare
oracle database


SQL주석 => --
 
최신버전 19c는 유료

다운로드
Oracle Database Express Edition
Windows 64 용 Oracle Database 11g Release 2 Express Edition (무료)


sqldeveloper
jdk 깔아놧으니 jdk 포함안된 64비트 다운로드

Oracle Database 11g Release 2 Express Edition(112) 압축풀면 생성  disk1 폴더생성 setup 실행
데이터베이스 관리하는 password설정 (학원수업 1234 설정)

시작 ->오라클데이터베이스폴더-> run SQL command Line 

run SQL command Line 

connect system 입력 -> 패스워드입력 -> show user (시스템은 데이터베이스 전체를 관리하는 관리자)
exit (종료)





 DBA(DataBase Administrator)용 계정: system
==>시스템 사용권한을 가진다. (데이터베이스의 관리자)


토트번호설정 : 톰캣 8080사용하고  오라클도 8080을 사용한다 같이쓰면 충돌
==>오라클의 토트번호를 바꿔줘야한다.
connect system -> 패스워드 ->
select dbms_xdb.gethttpport() from dual; (오라클 웹 포트 번호 확인)
exec dbms_xdb.sethttpport(9090); (오카클 웹 포트번호 바꾸기)

사용자 계정
create user scott identified by tiger; (데이터베이스의 사용자 scott 비밀번호 tiger)

권한설정
grant connect,resource to scott;
       ( connect : 연결한수있는권한 , resource : 자원을 쓸수있는권한 )


테이블을 생성하는 질의
creat table 테이블명 (컬럼명 컬럼타입)

컬럼 타입
 
 char(n) : 고정길이 문자형 데이터(1~2000byte) character (ex 학번,주민번호,우편번호등 )
 varchar2(n) : 가변길이 문자형 데이터(1~4000byte) variable (ex 주소,이메일)
 nchar(n) : 유니코드 고정길이(1~1000byte)한 글자당 2byte national
 nvarchar2(n) : 유니코드 가변길이 문자형(1~2000byte)한 글자당 2byte 
 number(n) : 수치 데이터 (정수,실수)
 date : 날짜데이터

 

show user;
connect scott/tiger;                            //연결되어있는 scott 확인
show user;                                       //



----------------------------------------테이블만들기(회원테이블생성)
creat table member(      //엔터
name varchar2(10),      //이름은 최대 10글자
userid varchar2(10),
pwd varchar2(10),
email varchar2(20),
phone char(13),
admin number(1) default 0,  --0:사용자 ,1:관리자
primary key(userid)     -- 무결성 제약조건(Data Integerity Contraint Rule) : 중복되면안되는 키값
);


-------------------------------------테이블에 레코드 추가
insert into member values('이소미','somi',1234','gmd@naver.com','010-2362-5157',0);   // member 테이블에 ( ) 에있는 값을 삽입하겠다.
insert into member values('하상오','sang12',1234','ha12@naver.com','010-5629-8888',1);   
insert into member values('김윤승','light',1234','youn1004@naver.com','010-9999-8282',0);   
                               -- SQL> 화살표 위쪽 : 전에했던 내용

------------------------------------테이블에 레코드추가 ( 값을나중에주는방법)
insert into member('컬럼명','컬럼명',.....)
values('값','값',....)





---------------------------------------------------------------------------------------
commit;
1. 모든 작업을 정상적으로 처리하겠다고 확정하는 명령어
2. 트랜젝션의 처리 과정을 데이터 베이스에 반영하기 위해서 변경된 내용을 모두 영구 저장한다.
3. commit 수행되면 하나의 트랜젝션 과정을 종료하게 된다.
4. transaction (insert,update,delete)작업 내용을 실제 DB에 저장 한다.
5. 이전 데이터가 완전히 update된다.
6. 모든 이용자가 변경한 데이터를 볼 수 있다.

rollback
1. 작업 문제가 발생햇을 때 트랜젝션의 처리 과정에서 발생한 변경 사항을 취소하고
   트랜젝션 과정을 종료시킨다.
2. 트랜젝션으로 인한 하나의 묶음 처리가 시작되기 이전의 상태로 되돌린다.
3. transaction(insert,update,delete)작업 내용을 취소한다.
   이전 commit한 곳 까지만 복구한다.



-------------------------------------------------------------------------------------------------
select*from tab;   ==> 모든 테이블을 보여준다.
 

select*from member where useid='somi';            --조건(where 컬럼명= '값'; )
select*from member where admin=1;               --관리자(admin=1;)



-----------------------------------------------------------------------레코드 변경 (update)

아이디가 'somi인 레코드의 폰 번호 변경  
update member set phone='010-1155-5678' where userid='somi';


---------------------------------------------------------------------레코드 삭제(delete)

아이디가 'somi'인 레코드 삭제
delete member where userid='somi';

----------------------------------------------------------------------테이블 삭제(drop)

drop:테이블을 삭제하기 위해서 사용되며 저장 되어 있던 데이터도 함께 삭제된다.



----------------------------------------------------------------------------------------------
select 컬럼명,컬럼명 from 테이블명;

=>선택한 컬럼들만 테이블로 보여줌

select*from 테이블명 ;

=> 선택한 테이블의 모든것을 보여줌

------------------------------------------------------------------------------------------------
제약조건(constraints)

primary key:레코드의 중복을 방지, 반드시 유일한 값, null 허용 안됨 ==>pk
ex)컬럼명 컬럼타입()  constraint 테이블명_컬럼명_pk primary key

unique: 반드시 유일한 값 또는 null값 (constarint생략가능 uk)
ex)컬럼명 컬럼타입() constraint 테이블명_컬럼명_uk unique
ex)컬럼명 컬럼타입()unique

not null : 반드시 값을 가져가야한다. ==> nn
ex)컬럼명 컬럼타입()  constraint 테이블명_컬럼명_nn not null

check : 지정한 조건에 일치하는 데이터값만 저장 가능 --> ck
ex)컬럼명 컬럼타입()  constraint 테이블명_컬럼명_ck check(age>=30)
----------------------------------------------------------------------------------------------------
시퀀스(sequence)
값이 일정한 규칙에 의해서 연속적으로 자동 증가 ==> 오라클 객체

ex) create cequence 테이블명_seq;
  insert into 테이블명(num)
  values(테이블명_seq.nextval) : 이런식의 사용

----------------------------------------------------------------------------------------------------

셀렉트(select)
테이블에 저장된 데이터를 검색할 때 사용한다.
전체 레코드를 검색하거나 where절을 사용하여 특정 조건에 맞는 레코드를 검색 할 수도 있다.


// select을 사용해서 검색시  숫자끼리 연산해서 간단한 계산식 가능


//as 별칭(alias)
   ex)select 컬럼명 as 제목, 컬럼명 as 제목 from emp;           ==> 컬럼명 바꿔서 보이게하기


//distinct:중복제거
  ex) select distinct 컬럼명 form 테이블명; 	 ==>테이블 중복되는 객체 제거


//emp테이블에서 급여가 300만원 이상인 사원 검색(아이디,이름,급여)
   ex) select 아이디컬럼명,이름컬럼명,급여컬럼명 from 테이블명 where 급여컬럼명>=300;


// 범위를 나타낼땐 between A and B
  emp 테이블에서 급여가 2000 만원이상 4000만원 이하인 사원검색(아이디,이름,급여)
    ex) select 아이디컬렴명,이름컬럼명,급여컬럼명 from 테이블명 where 급여컬럼명 between 2000 and 4000;


// 동시검색  (ex )여러가지 조건 동시검색 (아이디,이름,급여)
   select 아이디컬럼명,이름컬럼명,급여컬럼명 form 테이블명 where 이름컬럼명 in ('A','B');


// 정확하게 일치하는 경우가 아닌 임의의 문자 또는 문자열을 포함한 데이터를 검색 (ex 김씨성을 가진 사원 검색)
    select 아이디컬럼명,이름컬럼명,급여컬럼명 form 테이블명 where 이름컬럼명 like '김%';


// 두개의 조건을 만족 and (ex 관리부의 급여 3000이상)
  select 아이디컬럼명,이름컬럼명,급여컬럼명 form 테이블명 where 관리칼럼명='관리' and 연봉칼럼명>='3000';


// 부정 조건 (ex 이름중에 '이'자가 들어가지 않는 사원출력)

--------------------------------------------------------------------------------------------------------------------

와일드 카드 문자
%(퍼센트) : 없거나 여러개의 문자를 대체한다.
_(언더바) : 하나의 문자를 대체한다.
-------------------------------------------------------------------------------------------------------------------
컬럼의 데이터중에서 null값을 얻을 때 : is null
ex) select 컬럼명 from 테이블명 where 컬럼명 is null;

------------------------------------------------------------------------------
부정(not)
칼럼의 데이터중에서 null값이 아닌사람 : is not null    
ex) select 컬럼명 from 테이블명 where 컬럼명 is not null

부정--------------------------------------------------------------------------
not null ,   not in ,   not like ,     not between A and B

-----------------------------------------------------------------------------
order by : 오름차순 (기본값)
                 asc : 오름차순
                 desc : 내림차순

ex) select 칼럼명 from 테이블명 order by 기준할칼럼명 asc;

// 부서순으로 정렬 부서가 같으면 다시 급여순으로 정렬하는 SQL문
    select 출력할 칼럼명 from 테이블명 order by 부서칼럼명,급여칼럼명 desc;
---------------------------------------------------------------------------------------------------
group by 기준될 컬럼명

기준될컬럼명을 기준으로 그룹화  (분류 처리)

--------------------------------------------------------------------------------------------------
rownum : 테이블의 행의 숫자
             만들어졌을때의 숫자
ex)      select 컬럼명 , rownum from 테이블명;
조건식) select 컬럼명 from 테이블명 where rownum<=3;      --  3보다 같거나 작을때
---------------------------------------------------------------------------------------------------
select 안의 select 문으로 또한번의 검색이 가능
ex) select*from (select*from  ....내용');
---------------------------------------------------------------------------------------------------

select max(n) : n컬럼의 최대값 
select min(n) : n컬럼의 최소값

----------------------------------------------------------------------------------------------------
count(n) :  총 값을 검색해줌

avg(n): n컬럼의 평균을구해줌      (ex) select avg(point) 실적평균 from salesman;
sum(n): n컬럼을 더해줌

---------------------------------------------------------------------------------------------------
그룹으로 묶었을때의 조건식을 사용하기위해서는 (~~한 조건을 가지는 그룹)
ex) select 컬럼명 from 테이블명 group by 기준칼럼명 having count(*) >=비교숫자;

--------------------------------------------------------------------------------------------------
다른테이블과의 연결 join종류

[inner join]
on 다음 조인이 될대상의 조건(pk값)
테이블 약자설정 inner join 테이블 약자설정  on 약자.컬럼명 = 약자.컬럼명 조인시키기
ex)select s.sname from salesman s inner join sale s2 on s.sno=s2.sno and s2.cno='c4';

