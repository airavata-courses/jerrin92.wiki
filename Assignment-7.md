Before you begin, install ansible on your local machine or on the machine from which you are running the playbooks

1. Clone Django Portal or get the ansible directory from the load-balancing branch
2. Launch empty 6 or more centos7 servers on tacc. (1 haproxy instance, 3 consul server instance, any number of Django instances)
3. Ensure that the login user of tacc is centos and key of your local machine or the machine where you are running ansible is added to the hosts and centos can sudo without password. (Tip: Choose JS-API-Featured-Centos7-Oct-21-2017 8.GB image)
4. Add the apache airavata django portal's settings_local.py to ansible/roles/consul-client/files/settings_local.py
5. Ensure that the load balancer server's public IP is in the allowed hosts of settings_local.py
6. Add the private IP of ConsulSevers to ansible/roles/basic/files/serverlist.txt
7. Add all the public IP's of the server under the appropriate tags of ansible/hosts
8. Run `ansible-playbook playbook.yml` 
9. If there are no firewall issues when you access the IP of the haproxy server the Django server would show up

Troubleshooting:

Ports to whitelist: 22,53,80,1936,5000,8000,8300,8301,8400,85008600,8301,8600 (its better to open both TCP and UDP in these)

Check if the django portal server is running: http://django-portal-IP:8000
Check if consul servers are running: http://consul-server-IP:8500

