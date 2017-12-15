# Load Balancing Django Portal

## What is Load Balancing?

The project mainly involved working on setting up the load balancer for the Apache Airavata’s Django Portal. 

A load balancer improves the distribution of workload across multiple systems. It is mainly aimed at maximizing the resource usage and throughput of the cluster. Load balancing can be mainly classified into two types- software and hardware load balancing. Say for example you are trying to access google.com. Obviously, google receives millions of concurrent connections, which cannot be managed by any one single server. So, what actually happens is that the IP of google is mapped to thousands of web servers that serve the single page google.com. So, a load balancer actually helps to serve your website on multiple webservers thus saving a long time in case your website has a high amount of traffic associated with the same.

The hardware load balancing requires a dedicated machine, which controls the traffic that is directed to a website. Software load balancing, on the other hand, uses third-party software to route the traffic to your website. This project deals with the setup of a software load balancer. There are different types of algorithms as well to set up load balancers. Some of the major ones include round robin, weighted round robin, least connections, least response time. In the round-robin approach, the traffic is rotated among different web portals. Weighted round robin also similar to round robin, however, some servers have the higher priority associated with them. In the least connection, the traffic is routed to the server with least connections and in the least response time, the traffic is mapped to the server which has the highest speed of response.

### What were the solutions considered?

#### Nginx:
Nginx was initially released as webserver and proxy server. This is one of the most popular webservers in the market. It has manly major capabilities including load balancing. It has an open source version and a commercial edition. The open source version of nginx does not provide monitoring. However, if load balancing is the only concern this might not be the best choice. 

#### HAPRoxy
Open source solution to load balancing. One major advantage of HAProxy is that it’s only purpose is load balancing and is pretty easy to set up and configure. There are also a wide number of articles and tutorials to set up HaProxy quickly. It supports both layer 4 and layer 7 load balancing. HA proxy also provides a stats page so that you can monitor the servers. However, it does not have a webserver.

#### Ribbon
The ribbon came out of Netflix labs. Ribbon is one of the best load-balancer in the case of a microservice architecture. It uses Eureka which is a service discovery tool. It also provides the advanced feature of zone affinity, that is it favors the zone in which the calling service is hosted thus reducing latency and saving costs. As the ribbon is the latest among others the documentation available is less and finding information regarding the troubleshooting of issues is hard.

## Service Discovery
Service Discovery is the automatic detection of devices and services in the network. In our implementation, though a system can register itself to the cluster once it is up. If a server goes down there is no provision to bring up a replacement server automatically. That is the current cluster is not system aware. 

### What are the solutions considered?

#### Eureka
Eureka is a service discovery solution which came out of the Netflix labs. Eureka provides a weakly consistent view of services, using best effort replication.  When a client registers with a server that server will make an attempt to replicate to the other servers but provide no guarantee.     

#### Zookeeper
Zookeeper has a server node that requires a quorum of nodes to operate. It is highly flexible in building service discovery systems. As we need to build the entire system this might be pretty hard for new learners to pick up. In addition, even the health checking has to be implemented, which it may not be as effective as other systems.

#### Consul
Consul is provided by HashiCorp. It has server nodes and requires a quorum of nodes to operate. In addition, it has a very effective health checking, key-value store, and a great user interface. Unlike Eureka, it provides a strong consistency as servers replicate stat using the Raft protocol. 

After careful consideration and due to the ease of implementation consul was chose as the solution. 

## Major Components in Architecture

### Portal Server
The portal server has an instance of the Django portal running on port 8000 as well as a consul agent running on the same. The consul agent registers itself to the consul servers reading the configuration files present in the “/etc/consul.d/client/data.json”. The consul agent running on the machine would keep track of the state of the Django Portal with a tcp check on port 8000.

