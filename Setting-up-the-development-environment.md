**# Prerequisites**

***

   1. Scala 2.11.8
   2. Sbt 0.13.13




**# Getting The Project**

***

**1) To clone the project follow the command**

git clone git@github.com:piyushknoldus/lagom-scala-wordcount.git


**2) Steps to setup Kafka**

[Kafka](https://github.com/piyushknoldus/lagom-scala-wordcount/wiki/Setting-up-Kafka)

**3) Steps to setup Cassandra**

[Cassandra](https://github.com/piyushknoldus/lagom-scala-wordcount/wiki/Setting-up-Cassandra)


**4) Command to start all project**

sbt runAll

**Application runs on ports:**

Service locator is running at http://localhost:8000

Service gateway is running at http://localhost:9000

Service helloworld-consumer-impl listening for HTTP on 0:0:0:0:0:0:0:0:53110

Service helloworld-producer-impl listening for HTTP on 0:0:0:0:0:0:0:0:50798

Service twitter-consumer-impl listening for HTTP on 0:0:0:0:0:0:0:0:57411

Service twitter-producer-impl listening for HTTP on 0:0:0:0:0:0:0:0:62881


**5) Command to start the single project**

**Open Terminal And Type -**

sbt lagomServiceLocatorStart {module-name}-impl/run

**example:** $ project-root> sbt lagomServiceLocatorStart helloworld-producer-impl/run

**Open Another Terminal And Start Second Lagom Service -**

$ sbt {module-name}-impl/run

**example:** $ project-root> sbt helloworld-consumer-impl/run

For Json Format Refer below Link : - 



For Running Project Screen Shot Refer Below Link : - 

