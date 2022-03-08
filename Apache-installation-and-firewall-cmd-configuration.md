To install Apache, make sure you are in higher elevation and do yum install httpd 

Go into firewall settings and add the ports using the following lines:

firewall-cmd --add-port=(port_number)/tcp
firewall-cmd --add-port=(port_number)/tcp

*MAKE SURE TO PUT -PERMANENT SOMEWHERE IN THE LINE TO MAKE IT A PERMANENT ADDITION*

Then use systemctl enable httpd and systemctl start httpd to then start up the Apache on workstation.
