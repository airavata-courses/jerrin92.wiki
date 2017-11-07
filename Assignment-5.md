Automated the installation of consul server, consul client, and ha-proxy. Now when a server is spun up we can add the configurations to the /etc/init.d so that the system would automatically install the required components and register itself to the Consul server. 

However, currently working on creating ansible playbooks for this functionality as this might be a better option. 

In the current setup, there are 3 consul servers and these are considered to have a static private IP. That is, even if any of these servers go down and a new server is spun up, it too should have the same private IP. However, this might not be the case in the actual production environment. So, have added a django server script that is to be deployed on the haproxy server and would check the haproxy.cfg for servers that are currently active. As the public IP of the server remains constant at all times, any new server can contact the haproxy server and get the local IPs to which it can register itself. The installation scripts of haproxy are not updated with this information.

Ticket: https://issues.apache.org/jira/browse/AIRAVATA-2533

Pull request: 93f0766