The assignment has the following components -

Communication between the gateway and micro services is through Rabbitmq.
The services which include the gateway and microservices are dockerized and deployed on JetStream. The ui is not dockerized. The build and deployment on the JetStream are automated using Jenkins.

URL : http://149.165.168.88:4201/ - Test the website.

Jenkins url: http://149.165.168.88:8080

To set up the project on the local machine:

Please refer the assignment 1 wiki for further reading

Clone the master branch and use the code in Assignment2

## RabbitMQ
`docker run -d --hostname my-rabbit --name some-rabbit -p 15672:15672 -p 5672:5672 rabbitmq:3-management`

## MySQL
`docker run --name mysql-cont -p 3306:3306 -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=test -d mysql:5.5`

## Start the Gateway:

* `cd gateway`
* `python gatway.py`

## MicroService 1


Build Image: 
* `cd ms1`
* `docker build -t ms1 .`
* `docker run -it --name msone -p 3000:3000 --link some-rabbit:rabbithost --link mysql-cont:mysqlhost ms1`

## MicroService 2

Build Image: 
* `cd ms2`
* `docker build -t ms2 .`
* `docker run -it --name mstwo1 -p 3001:3001 --link some-rabbit:rabbithost --link mysql-cont:mysqlhost ms2`

**User Interface:**
* cd userInterface
* `npm install`
* `ng serve`
* Visit: 'localhost:4200'