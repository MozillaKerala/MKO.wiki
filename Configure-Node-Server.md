# Configure Node Server

In NodeJS, there is not much configuring to running node. But node is not efficient in handling many duties of a complete web server. So by default, we do not want to run node in PORTs lesser then 1024. We use either Apache or Nginx to handle those functions for node. I prefer Nginx due to it's efficient web serving capabilities.

Thus here we will run node in PORT 8080 and we will configure Nginx to bypass PORT 80 to PORT 8080 with CNAME given under parked domain.

**Note : <domain_name> is to be replaced with your domain name. Eg: mozillakerala_org**

