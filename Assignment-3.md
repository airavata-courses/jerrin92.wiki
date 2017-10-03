## Need 4 servers for the load balancer to work. 

1. Configure the Airavata-Django portal on 3 web servers
2. Install haproxy on one of the servers
3. Replace the default haproxy.cfg with haproxy.cfg in the Django-fork
4. Replace the backend server IP address with the IP address of the other 3 servers
5. Access the loadbalancer ip on your browser.
