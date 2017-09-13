Please refer the assignment 1 wiki for further reading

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