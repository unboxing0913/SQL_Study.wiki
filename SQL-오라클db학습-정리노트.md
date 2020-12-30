오라클 SQL Developer


+

name local-system
사용자이름 system
비밀번호 1234 비밀번호저장체크 

scott사용자 비밀번호 tiger

local-system
show user;


-----------------------------------------------------

hr은 공부하기위한 사용자

hr 사용하기위해 
alter user hr account unlock identified by 1234;            //lock을 풀면서 비밀번호 1234설정

이후 hr을 사용하기위한 사용자설정
+ 
name : local-hr
사용자이름 : hr
비밀번호 : 1234         비밀번호저장체크


--------------------------------------------
local-system
사용자생성

사용자이름 Shop
1234
1234
기본 테이블스페이스users
임시 테이블스페이스 temp

이후 편집

부여된 롤
connect,resource 권한부여

할당량 10
단위 M
-----------------------------------------
system
shop 테이블생성

테이블이름 : memberTBL

이름 : memberID 로수정
유형 : varchar2
크기 : 8

이름 : membername
유형 : nchar
크기 : 5

------------------------------------------
테이블 편집 앞부분 프라이머리키 (열쇠모양) 체크


local-Shop 만들고

membertbl

producttbl 테이블 만들기

우클릭 행삽입

sql 코드


도구 - sql 워크시트-접속에 로컬샵


테이블삭제 : 테이블 -> 삭제

------------------------------------------------------------------
sql 워크시트로 생성하기

=================================
★select문에서 조건을 섞어 사용할때 순서(위치)★
select from
where
group by
having
order by
=================================

★SQL 분류★
▶DML(Data Manipulation Language)
==>SELECT, INSERT, UPDATE, DELETE
==>선택 , 삽입 , 수정 , 삭제
==>적용대상은 테이블의 행

▶DDL(Data Definition Language)
==>CREATE, DROP, ALTER
==>생성 , 삭제 , 수정
==>적용대상은 데이터베이스 개체 (ex 테이블)

▶DCL(Data Control Language)
==>GRANT, REVOKE
==>권한 부여 , 권한 취소  

=================================
▶테이블 구조보기
desc 테이블명;

▶테이블생성 
create table 테이블명;
create table 테이블명(
테이블내용
);

▶테이블삭제
drop table 테이블명;

▶사용자만들기
ex)create user
create user 사용자명 identified by 비밀번호
default tablespace users
temporary tablespace temp;

▶dual
가상 테이블

▶currval
현재 값을 알수있는함수
ex) sysdate.currval

▶현재 시퀀스 값 조회
select 시퀀스명.currval from dual;

▶변경
ex) alter 
     strat with 시작값;
     increment by 증감값;

▶수정 (조건이없을경우 전부 수정함)
ex) update 테이블명
     set 바꿀컬럼명 = 값
     where 조건컬럼명=조건값

▶권한부여
ex) grant
grant connect,resource,dba to 사용자명;

▶순번매기기 (시퀀스)
ex)create sequence 순번컬럼명;
호출 > 순번칼럼명.nextval

▶조건 두개 만족
and
▶조건 두개중 하나만 만족
or

▶in ( ) 함수             --원하는 조건만족
select 검색할 컬럼명 from 테이블명 where 조건컬럼명 in (조건값 , 조건값 , 조건값);

▶like 연산자, % 무엇이든허용, _:한글자와 매치
ex)
select 검색할컬럼명 from 테이블명 where 조건컬럼명 like '김%';

▶Union : 두 쿼리의 결과의 중복값을 제거해서 보여준다
   UnionAll :  중복된값도 전부 다 보여준다.

▶subquery   --하위쿼리
select문 안의 select문을 통하여 하위컬럼값을 생성한뒤 조건식
ex)select username,height from usertbl
    where height > (select height from usertbl where username='김경호');

▶any -- 두개 이상의 기준값이 있을때 (한가지만 만족해도됨)
ex)select username, height from usertbl 
    where height >= any(select height from usertbl where addr='경남');

▶all -- 두개 이상의 기준값이 있을때 (모두 만족해야 됨)
ex)select username, height from usertbl 
    where height >= all(select height from usertbl where addr='경남');

▶order by( default : ascending)
order by 기준값 asc;   -- 오름차순(기본값)
order by 기준값 desc;  -- 내림차순

▶order by(기준값)desc nulls last; 
   null값을 제일뒤에 검색

▶distinct (중복제거)
select문 다음 절에 사용
ex) select distinct 컬럼명 from 테이블명;

▶rownum(조회된 순서대로 순번매기기)

ex)select 검색할 컬럼명 from 테이블명 
    where rownum <=5;          -- 5명까지만 조회할때 
ex)마지막에 써서 조건을 검색할땐 괄호
    select 검색할컬럼명 from
    (select 검색할컬럼명 from 테이블명 order by 기준컬럼명 asc)
            where rownum <=5 ;   

▶group by
select 검색할칼럼명 from 테이블명 group by 그룹화시킬칼럼명;
ex)만약 연산값이 필요할경우엔 앞에 연산함수를 써줌
    select 컬럼명,sum(연산되야하는 컬럼명) from 테이블명 group by 그룹화시킬컬럼명;

▶워크시트 연산식
ex)각각 아이디별로 구매한 구매액의 총합
select 검색할컬럼명 as "사용자 아이디" , sum(상품컬럼명*금액컬럼명) as "총 구매액"
    from 테이블명 group by 그룹화기준할 컬럼명;

▶trunc(숫자 as 변환할 형식) 평균의 소수점 제거
select trunc(avg(평균구한컬럼)) from 테이블명;

▶cast(숫자 as 변환할 형식) 함수 소수점 조절
select cast(avg(평균구한컬럼)as number(5,3) from 테이블명;     --총5개숫자 3개의 소수점자리

★기본적인 집계함수 ====================
▶count(n) -- 행의 개수를 센다.
select count(기준될칼럼명) from 테이블명

▶max(n) -- 칼럼안의의 최고값
select max(기준될칼럼명) from 테이블명

▶min(n) -- 칼럼안의 최소값
select min(기준될칼럼명) from 테이블명

▶ avg( )       --평균
select avg(평균값 구할 컬럼) from 테이블명;

▶mod(n1,n2) -- n1을 n2로 나눈 나머지값을 반환


▶ sum(n)    --칼럼안의 합계를 계산
select sum(합계계산할칼럼명) from 테이블명

▶concat(테이블명,테이블명) , 테이블명 || 테이블명 
테이블 검색결과시 테이블을 합쳐서 출력 (셀 병합)

==================================

▶having -- HAVING 절은 해석상 WHERE 절과 동일하다. 단 조건 내용에 그룹 함수를 포함하는 것만을 포함.
ex)그룹화 해서 계산했을시 조건을 찾을때
select 검색할 컬렴명 , sum(계산할컬럼명*계산할컬럼명)
from 테이블명
group by 그룹화시킬컬럼명
having sum(계산할컬럼명*계산할컬럼명);

▶rollup( ) --GROUP BY 절과 같이 사용 되며, GROUP BY절에 의해서 그룹 지어진 집합 결과에 대해서 좀 더 상세한 정보를 반환하는 기능을 수행
ex)그룹화를 좀더 상세하게 반환 (전체의 합 또는 중간합까지 계산해준다)
select 검색할 컬렴명 , sum(계산할컬럼명*계산할컬럼명)
from 테이블명
group by roll up(그룹화시킬컬럼명);

▶Grouping(컬럼명)
GROUPING 함수는 그룹쿼리에서 사용하는 함수로 파라미터의 평가값이 NULL 이면 1,
NULL 이 아닌 경우에는 0을 반환합니다.

▶grouping_id(컬럼명)  --추가행 여부를 0,1 로 구분해준다
select 검색할 컬렴명 , sum(계산할컬럼명*계산할컬럼명), grouping_id(칼럼명)
from 테이블명
group by roll up(그룹화시킬컬럼명);

▶select을 사용하여 테이블에 정보넣기
ex)create table testtbl4(empid number(6),fisrname varchar2(20),
    lastname varchar2(25),phone varchar2(20));

▶Update
ex)insert into testtbl4 
SELECT employee_id, first_name,last_name,phone_number
from hr.employees;      --hr.employees (도트연산자를사용해 다른사용자에있는 테이블정보를 호출할수있다)

▶Merge    -- 테이블을 합친다
merge into 변경될테이블명(타겟테이블명) 변경될테이블명칭
using 변경할 기준이되는 테이블명(소스테이블명)(ex)select 컬럼명 from 조회할테이블명) 변경할 기준이되는테이블 명
on(소스테이블명칭.기준될컬럼명 = 타겟테이블명.기준될컬럼명)
when matched then           --일치할때
    update set 소스테이블명칭.addr=타겟테이블명칭.addr             --일치할때 업데이트(수정)해라 조건에맞는 
    --target 테이블에 source 테이블의 행이 있고 사유가 '회원탈퇴'라면 
    delete where 타겟테이블명칭.changetype='회원탈퇴';
    --target 테이블에 source 테이블의 행이 없으면 새로운 행을 추가한다.
    when not matched then    --일치하지않을때
    insert(안에 입력할 컬럼명) values(소스테이블명.연결시킬컬럼명);

▶partition by 나눌 컬럼명

▶
ascii('문자') --문자를 입력하면 아스키코드값으로 변경
chr(숫자) --숫자를 아스키코드표 문자로 변경
asciistr('문자') -- 문자를 아스키코드의 유니코드값으로 변경
unistr('유니코드') -- 아스키코드의 유니코드값을 문자로 변경
length('문자') --문자 길이를 보여줌
replace('문자열' or 열 이름, '바꾸려는 문자열', '바뀔 문자열')   --특정문자열을 바꿔줌
substr('문자열' or 열 이름, 추출시작할 글자위치, 추출할 총 글자수 ) --문자열 일부 추출
reverse('문자열') -- 문자열 위치 반전
ltrim('문자열','조건') -- 왼쪽의 위치한 조건 삭제 (조건없을시 공백삭제)
rtrim('문자열','조건') -- 오른쪽의 위치한 조건 삭제(조건없을시 공백삭제)
trim('문자열','조건') -- 양쪽의 위치한 조건 삭제 (조건없을시 공백삭제)
regexp_count('문자열','조건') -- 문자열에 속한 조건글자수 검색
row_number() over(컬럼명) -- 컬럼명이 조회된 순서대로 순서매기기
dense_rank() over(컬럼명) -- 컬럼명이 조회된 순서대로 순위매기기 (같은값은 공동처리)

ex)select ascii('A'),chr(65),asciistr('한'),unistr('\d55c')from dual;
ex)length('문자')    --길이
ex)select replace('오늘 저녁은 매우 덥다','덥다','춥다') from dual;
ex)select substr('오늘도 데이터베이스 공부 했다',5,10) from dual;
ex)select reverse('ORACLE') from dual;
ex)select ltrim('           oracle                ')from dual;
ex)select rtrim('$$$$oracle$$$$','$')from dual;
ex)select trim('           oracle                ')from dual;
ex)select regexp_count('오늘도 오늘도 내일도 모레도 ','도') from dual;
ex)select row_number() over(order by height desc)"키큰순위",
      userName,addr,height from usertbl;
    select addr,row_number() over(partition by addr order by height desc,userName asc)"지역별 키큰순위",
      userName,addr,height from usertbl;
ex)select dense_rank() over(order by height desc)"키큰순위",
    userName,addr,height from usertbl;
--------------------------------------------------------------------

데이터 사전(data dictionary):데이터베이스를 구성하고 운영하는데 
필요한 모든 정보를 저장하는 특수한 테이블 데이터베이스가 생성되는
시점에 자동으로 만들어 진다.

▶전체보기 select*from dict;
user : 현재접속해있는사용자
all : 전체사용자

---------------------------------------------------------------------

인덱스(index) : 데이터베이스에서 데이터 검색 성능의 향상을 위해 테이블 열에 사용하는 객체

인덱스 확인
▶select*from user_indexes;
   select * from user_ind_columns;

인덱스 생성
▶create index 인덱스사용할이름 on 테이블명(컬럼명);

인덱스 삭제
▶drop index 삭제할인덱스이름;

---------------------------------------------------------------------

뷰(view) : 가상 테이블이라고도 부른다. 하나 이상의 테이블을 조회하는 select문을 저장한객체를 말한다.

뷰를 사용하기 위한 권한부여
▶grant create view to 사용자명;  --system에서 권한주기

사용자 뷰 확인
▶select * from user_views;

뷰 생성
▶create view 뷰이름 as (select 문);

뷰삭제(뷰는 실제데이터가 아니므로 뷰를삭제해도 테이블이나 데이터는 삭제되지 않는다)
▶drop view 뷰이름;

뷰보기
▶select 컬럼명 from 뷰이름;
---------------------------------------------------------------------
제약 조건
테이블의 특정 열에 지정 
로그인에 사용할 아이디나 이메일 주소를 중복되지 않도록 설정
회원 가입 할 때 이름 생년월일 등의 데이터는 필 수 입력 항목으로 두어 빈값(null)을 허용하지 않도록 지정
not null : 지정한 열에 null을 허용 안함,null을 제외한 데이터의 중복은 허용
unique : 지정한 열이 유일한 값을 가져야 한다.  단, null은 값의 중복에서 제외
primary key : 지정한 열이 유일한 값이며 null을 허용하지 않는다. (primary key는 테이블에서 하나만 지정 가능)
foreign key : 다른 테이블의 열을 참조하여 존재하는 값만 입력 할 수 있다.
check : 설정한 조건식을 만족하는 데이터만 입력 가능

데이터 무결성
데이터베이스에 저장되는 데이터의 정확성과 일관성을 보장한다는 의미
개체 무결성(entity integrity) : 테이블 데이터를 유일하게 식별 할 수 있는(기본키는 반드시 값을 가지고 있어야 하며 NULL이 될 수 없고 중복 될 수도 없다)
참조 무결성: 참조 테이블의 외래 키값은 참조 테이블의 기본 키로서 존재해야 하며 null이 가능

-------------------------------------------------------------------
user_constraints 데이터 사전 (dictionary)

owner : 제약 조건 소유 계정
constraint_name : 제약 조건 이름(직접 지정하지 않을 경우 오라클이 자동으로 지정)
constraint_type: C:check,not null
                     U:unique    (유일값)
                     P:primary key
                     R:foreign key
table_name : 제약 조건을 지정한 테이블 이름

제약조건 확인
▶select owner,constraint_name,constraint_type,table_name from user_constraints; 

테이블을 만들면서 제약조건 만들기
▶
ex) create table 테이블명(
     컬럼명 varchar2(20) constraint 제약조건명 not null,
     );

테이블 수정으로 제약조건 만들기
▶
ex) alter table 테이블명
     modify(컬럼명 not null);

생성한 테이블에 제약 조건 이름 직접 지정해서 추가
▶
ex)alter table 테이블명
    modify(컬렴명 constraint 제약조건이름 not null);

제약조건 이름수정
▶
ex) alter table 테이블명
     rename constraint 기존제약조건이름 to 바꿀제약조건이름; 

제약조건 삭제
▶
ex) alter table 테이블명
     drop constraint 삭제할제약조건명 

제약조건 foreign key 의 연결
    참조하는 대상의 테이블을 부모, 참조하는 테이블을 자식으로 본다
    키값설정은 존재하는걸로해야한다.
▶ 테이블을 생성할때 연결
create table 테이블명(
컬럼명 number(4) constraint 제약조건이름 references 참조할테이블명(참조할 primary key 컬럼명)
);

서로 키값이 연결되어있을때 하위키값을 지워도 상위코드의 키값도 같이지워준다.
▶on delete cascade
create table 테이블명(
컬럼명 number(4) constraint 제약조건이름 references 참조할테이블명(참조할 primary key 컬럼명) on delete cascade
);

제약조건 check 범위지정 사용
▶테이블을 생성할떄 범위지정
create table 테이블명(
컬럼명 varchar2(20) constraint 제약조건이름 check(범위지정),           ex)length(login_pwd)>3
 );

제약조건 확인
▶
    select owner,constraint_name,constraint_type,table_name
    from user_constraints
    where TABLE_NAME like 'TABLE_UNIQUE%';
                                     'TABLE_PK%'
                                     'TABLE_CHECK'
---------------------------------------------------------------------
join 두 개 이상의 테이블을 연결하여 하나의 테이블처럼 사용하는 방식0000
▶ 같은테이블 기본적 조인방법
   ex)select 별칭.출력할컬럼명 
       from 테이블 별칭 join 테이블 별칭 on 별칭.컬럼명=별칭.컬럼명;

▶테이블을 별칭으로 설정한뒤 where문으로 테이블 연결
   ex) select *
    from 테이블 별칭,테이블 별칭
    where 별칭.연결할칼럼명=별칭,연결할칼럼명



▶외부조인 : 두 테이블 간 조인 수행에서 조인 기준 열의 어느 한쪽이 null이어도 강제로 출력하는 방식
                (+)기준
왼쪽 외부 조인 : where table1.col1=table2.col2(+)
오른쪽 외부 조인 : where table1.col1(+)=table2.col2
---------------------------------------------------------------------
SQL-99(표준 문법)  Join
▶ex)natural join 방식 (자동으로 이름과 자료형이 같은열 찾아줌)
 select e.empno,e.ename,e.job,e.hiredate,e.sal,e.comm, 
    deptno,d.dname,d.loc --deptno 주목
    from emp e natural join dept d --이름과 자료형이 같은 열을 찾은 후 그 열을 기준으로 조인
    order by deptno,e.empno;
   
▶ex)join using 방식 (using으로 기준열을잡아줌)
select e.empno,e.ename,e.job,e.hiredate,e.sal,e.comm, 
    deptno,d.dname,d.loc --deptno 주목
    from emp e join dept d using(deptno) --(조인에 사용할 기준 열)
    where sal>=3000
    order by deptno,e.empno;

▶ex)join on 방식 
select e.empno,e.ename,e.job,e.hiredate,e.sal,e.comm, 
    e.deptno, --실제테이블명 써줘야함 (주의)
    d.dname,
    d.loc --deptno 주목
    from emp e join dept d on(e.deptno=d.deptno)--조건이 from절에 들어감
    where sal<=3000
    order by e.deptno,empno;   



▶ex)inner join 방식 : 정확하게 일치하는값일때 많이사용
select *
from buytbl
inner join usertbl on buytbl.userid=usertbl.userid
where buytbl.userid='jyp';
   
▶outer join : 외부조인    (outer 생략가능)
select e1.empno,e1.ename,e1.mgr, --왼쪽 외부조인
       e2.empno as mgr_empno,
       e2.empno as mgr_ename
       from emp e1 left outer join emp e2 on(e1.mgr=e2.empno)
       order by e1.empno;

select e1.empno,e1.ename,e1.mgr, --오른쪽 외부조인
       e2.empno as mgr_empno,
       e2.empno as mgr_ename
       from emp e1 right outer join emp e2 on(e1.mgr=e2.empno)
       order by e1.empno;       
       
select e1.empno,e1.ename,e1.mgr, --양쪽 외부조인
       e2.empno as mgr_empno,
       e2.empno as mgr_ename
       from emp e1 full outer join emp e2 on(e1.mgr=e2.empno)
       order by e1.empno;     

※외부조인안의 외부조인은 처음 외부조인의 결과값의 외부조인
---------------------------------------------------------------------
PL/SQL   (SQL언어)
set serverout on; -- 화면에 결과를 출력하기위해서 사용

declare
(   -- 변수선언해주는부분)

begin
(      --안에는 내용  )
end;
------------------------

dbms_output.put_line('화면에 출력할내용' || 변수입력 ); 

db에서의 대입연산자(초기화)      :=

변수값을 상수화 : 변수명 constant 타입명 := 변수값 ; 

변수에 값을 안주는것을 방지하기위한 not null
변수명 변수타입 not null:= 10; 

변수에 값을 안주는것을 방지하기위한 not null 혹시라도 안줫을땐 defult값 10
변수명 변수타입 not null default 10; 

참조형 타입을 지정하는방법  (참조테이블명컬럼의 타입을 사용)
변수명 참조할테이블명.참조할컬럼명%type := 값; 

selet문으로 참조방법 
declare
변수명 테이블명%rowtype; --하나의 행전체
begin
select 컬럼명,컬럼명,컬럼명 into 변수명 from 테이블명 
end;

▶if문(조건문) (사용가능 조건이 끝날땐 then 을 붙여줘야한다.) (java { } 대신)
if 조건식  then
end if;

elsif문 (if 문에서 여러개의 조건을 사용할때)(java의 else if)
if 조건식 then
elsif 조건식 then     (else if로 했을땐 end;문이 
안닫힘)
else
end if;


▶case문 (java의 swith 문)

case truec(조건)
      when 1 then (조건이 1일때) 
      when 2 then (조건이 2일때) 
      when 3 then (조건이 3일때)
      when 4 then (조건이 4일때)	
      else 
      (조건이 없을때) 
end case;

case
    when (조건1) then (조건이 1일때)
    when (조건2) then (조건이 2일때) 
    when (조건3) then (조건이 3일때)
    when (조건4) then (조건이 4일때)
    else
    (조건이 없을때)
end case;

▶ loop (반복문)
loop
      반복할 실행문
      exit when (반복을 종료할 조건)
end loop;

▶ while loop (java의 while문)(조건에 맞을시 종료)
while 조건 loop

end loop;

▶for (반복문) (java의 향상된for문과 비슷)
       
       for 변수 in 0..4 loop  (ex 0부터 4까지반복)
       end loop;
   
       for 변수 in reverse 0..4 loop  (ex 0부터 4까지반복)(역순으로)
       end loop

▶continue : 계속하다.

▶타입 만들기
TYPE 타입명 IS RECORD( -- 타입선언
     타입에들어갈컬럼명 타입 
   ex)deptno number(2) not null :=99;	
);

▶레코드만들기
declare
TYPE 타입명 IS RECORD( -- 타입선언
      타입이름 타입	
);
변수명 (만든)타입명; -- 만든타입으로 변수선언
begin
(만든)변수명.(만든)타입 := 값  (값을줄때 다른테이블.컬럼명 으로 그 테이블의 타입을 줄수있다.)
end;

insert into 테이블 values 만든레코드; (테이블과 레코드의 컬럼이 같으면 레코드만으로 values설정 가능)

▶만든 레코드 수정

컬럼 값을 수정해준뒤

update 테이블명
set row = 레코드명  (수정된 레코드의 전체값을 주기위해 row를 사용)
where 조건;
end;


▶예외처리
exception 
 when 예외처리 then


예외처리 종류 no_data_found
                  too_many_rows 
---------------------------------------------------------------------

메모장 저장방법 
c: d: ==> SQL foler 생성
폴더안에  저장 메모장형식으로 열면 저장됨