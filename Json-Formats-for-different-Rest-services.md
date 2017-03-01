### A) Json-Formats for HelloWorld Service

**1) Get Call to view the initial welcome message : -**

**Request**  : - http://localhost:9000/api/hello/knoldus 

**Response** : - Hello, knoldus!


**2) Post call to change message : -**

**Request**              : - http://localhost:9000/api/hello/knoldus

**Body** (in raw format) : - {"message":"are you fine"}

**header**               : - Content-Type - application/json

**Response** : -  Status : 200 Ok


***3) Get call to view top 100 word count : -***

***Request***  : - http://localhost:9000/api/wordcount

***Response*** : - 

     {
 	"you": 2,
 	"how": 1,
 	"fine": 1,
 	"are": 2
     }

***4) Get call to consume messages from Kafka : -***

***Request***  : - http://localhost:9000/api/foo

***Response*** : - are you fine