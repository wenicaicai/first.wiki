Welcome to the first wiki!

关于分页查询语句：
--创建测试表
create table pagetest
(
id int identity(1,1) not null,
col01 int null,
col02 nvarchar(50) null,
col03 datetime null
)

--搜索生成的数据
select * from pagetest order by col03 desc

--瞬间创建数据
declare @i int
set @i=0
while(@i<100000)
begin
    insert into pagetest select cast(floor(rand()*100000) as int),left(newid(),10),getdate()
    set @i=@i+1
end

--网上测试查询速度较为快的语句（基于id自增）
select top 5000 * from pagetest
where id>(select max(id) from (select top 9900 id from pagetest order by id)a)
order by id

--网上的测试速度的方法
declare @begin_date datetime
declare @end_date datetime
select @begin_date = getdate()

select top 5000 * from pagetest
where id>(select max(id) from (select top 9900 id from pagetest order by id)a)
order by id

select @end_date = getdate()
select datediff(ms,@begin_date,@end_date) as '毫秒'

--learn about sqls
1.create table dept,emp
create table dept
(
deptno int primary key,
dname varchar(15),
loc varchar(50)
)

create table emp(
empno int primary key,
ename varchar(15),
job varchar(10),
mgr int,
hiredate date,
sal decimal(7,2),
comm decimal(7,2),
deptno int,
foreign key(deptno) references dept(deptno)
)

create table emp_bonus
(
empno int,
received date,
type int,
foreign key(empno) references emp(empno)
)

--插花神仙
--插dept
insert into dept(deptno,dname,loc)
values(10,'ACCOUNTING','NEW YORK')
insert into dept(deptno,dname,loc)
values(20,'RESEARCH','DALLAS')
insert into dept(deptno,dname,loc)
values(30,'SALES','CHICAGO')
insert into dept(deptno,dname,loc)
values(40,'OPERATIONS','BOSTON')

--插emp
insert into emp(empno,ename,job,mgr,hiredate,sal,comm,deptno)
values(7369,'SMITH','CLERK',7902,'1980-12-17',800,NULL,20)

insert into emp(empno,ename,job,mgr,hiredate,sal,comm,deptno)
values(7499,'ALLEN','SALESMAN',7698,'1981-02-20',1600,300,30)

insert into emp(empno,ename,job,mgr,hiredate,sal,comm,deptno)
values(7251,'WARD','SALESMAN',7698,'1981-02-22',1250,500,30)

insert into emp(empno,ename,job,mgr,hiredate,sal,comm,deptno)
values(7566,'JONES','MANAGER',7839,'1981-05-01',2975,NULL,20)

insert into emp(empno,ename,job,mgr,hiredate,sal,comm,deptno)
values(7654,'MARTIN','SALESMAN',7698,'1981-09-28',1250,1400,30)

insert into emp(empno,ename,job,mgr,hiredate,sal,comm,deptno)
values(7698,'BLAKE','MANAGER',7839,'1981-05-01',2850,NULL,30)

insert into emp(empno,ename,job,mgr,hiredate,sal,comm,deptno)
values(7782,'CLARK','MANAGER',7839,'1981-06-09',2450,NULL,10)

insert into emp(empno,ename,job,mgr,hiredate,sal,comm,deptno)
values(7788,'SCOTT','CLERK',7566,'1982-12-09',3000,NULL,20)

insert into emp(empno,ename,job,hiredate,sal,comm,deptno)
values(7839,'KING','PRESIDENT','1981-11-17',5000,NULL,10)

insert into emp(empno,ename,job,mgr,hiredate,sal,comm,deptno)
values(7844,'TURNER','SALESMAN',7698,'1981-09-08',1500,0,30)

insert into emp(empno,ename,job,mgr,hiredate,sal,comm,deptno)
values(7876,'ADAMS','CLERK',7788,'1983-01-12',1100,NULL,20)

insert into emp(empno,ename,job,mgr,hiredate,sal,comm,deptno)
values(7900,'JAMES','CLERK',7698,'1981-12-03',950,NULL,30)

insert into emp(empno,ename,job,mgr,hiredate,sal,comm,deptno)
values(7902,'FORD','ANALYST',7566,'1981-12-03',3000,NULL,20)

insert into emp(empno,ename,job,mgr,hiredate,sal,comm,deptno)
values(7934,'MILLER','CLERK',7782,'1982-01-23',1300,NULL,10)

--插 emp_bonus
insert into emp_bonus(empno,received,type)
values(7934,'2005-03-17',1)
insert into emp_bonus(empno,received,type)
values(7934,'2005-02-15',2)
insert into emp_bonus(empno,received,type)
values(7839,'2005-02-15',3)
insert into emp_bonus(empno,received,type)
values(7782,'2005-02-15',1)
