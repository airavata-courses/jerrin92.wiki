**RabbitMQ**
`docker run -d --hostname my-rabbit --name some-rabbit -p 15672:15672 -p 5672:5672 rabbitmq:3-management`

**MySQL**
`docker run --name mysql-cont -p 3306:3306 -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=test -d mysql:5.5`

**MicroService 1**


Build Image: 
Got to ms1 dir
`docker build -t ms1 .`


`docker run --name msone -p 3000:3000 --link mysql-cont:mysqlhost ms1`

**MicroService 2**

Build Image: 
Go to ms2 dir
`docker build -t ms2 .`

`docker run --name mstwo -p 3001:3001 --link mysql-cont:mysqlhost ms2`

**Microservice 3**

`docker run -it --name msthree -p 5000:5000 --link some-rabbit:rabbithost ms3`

**UI**
Go the userInterface directory

`npm install`
`npm start`