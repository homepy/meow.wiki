1. Web

MVC Framwork： Spring Web MVC 3

Javascript Library： JQuery

CSS Framework： Twitter Bootstrap 3

Validation: JQuery Validation Plugin



3. Database

数据库设计基本原则: 见DataBase的相关章节

ORM Framework： 

追求高性能的应用，如各种Web服务，当然就是MyBatis了。如果项目再简单点，Spring JDBC其实也不错。

传统数据库: MariaDB

数据库连接池: c3p0

NOSQL数据库: Cassandra


3. Services

Security Framework： Apache Shiro

JMS： ActiveMQ

Schedule： Quartz


4. Utilizes

General： Apache Commons

XML： JAXB 2

JSON： fast json

Logging: Slf4j作为入口，Log4j 1.x作为实现

5. Test

Unit Test： JUnit, AssertJ作为Assert语句库


6. Development Environment

JDK 8
Tomcat 7
Maven 3
Log4jdbc

最后，用Jenkins做持续集成, Sonar做代码质量检查