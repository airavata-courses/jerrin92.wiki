Added Python script to automatically generate the Consul configuration file in the server as well as the in client servers. Now, when the python scripts are run this would automatically curl for the public ip from a remote endpoint and generate the configuration file with this dynamic information. In addition, having a python file generate the configuration file would increase the flexibility at a later point of time to add dynamic content to the configuration. Also added the consul startup script for the client servers. The script would start the consul as well as run the django server on 0.0.0.0:8000


Ticket: https://issues.apache.org/jira/browse/AIRAVATA-2533
Commits: 4960b10 & e249ecd



