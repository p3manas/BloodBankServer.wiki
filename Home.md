Welcome to the BloodBankServer wiki!

1> pre - setup
   1.1  Java 7 
   1.2 Tomcat web server 7
   1.3 oracle express edition 10g download and setup.
   1.4 then click on sql plus and login as system/admin as mention during setup of oracle.
### then sql> SET PAGESIZE 200;
### sql> SET LINESIZE 140;
### **sql> @{yourpath}\way4cause\src\main\webapp\db\support.sql**

2> place this in tomcat web app folder
{yourpath}\way4cause\src\main\webapp\setup\way4cause.war
3> run startup.bat 

4> use this url for login screen 
http://localhost:8080/way4cause/givelife/login

sample data :+1: 

{

"firstName":"Manas",
"lastName":"pradhan",
"dob":"2015-05-16T10:20:20.111Z",
"bloodGrp":"o+ve",
"mobileNo":"9986546387",
"email":"p3manas@gmail.com"
}

for donor req :+1: 

http://localhost:8080/way4cause/givelife/donor

sample data:

{

"userId":"-419432624"
}

seeker req :8ball: 

http://localhost:8080/way4cause/givelife/seeker

{

"bloodReq":"o+ve",
"location":"KR PURAM"
}
