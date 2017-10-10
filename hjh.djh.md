Create table Students
(name varchar(20), DOB Date, Roll_no Number(10));
Insert into Students
values('Teju', to_date('1995/12/15', 'yyyy/mm/dd'), 1315);
Alter table Students
Add fathers_name varchar(20);
Alter table Students
Modify fathers_name varchar(30);
Alter table Students
Rename column fathers_name to mothers_name;
Drop column name;



Select roll_no from Students;


select * from Students;
update Students set mothers_name='sandhya' where roll_no=1332;

delete from Students where roll_no=1332;

Truncate table Students;