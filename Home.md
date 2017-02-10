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
