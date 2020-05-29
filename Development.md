### Set the log file

If you don't have access to `/var/log/` you have 2 options:

* Create /var/log/opal/webservices.log  
  `sudo mkdir /var/log/opal/`  
  `sudo touch /var/log/opal/webservices.log`  
  `sudo chmod 777 /var/log/opal/webservices.log` (or change the owner of the file)  
  or
* Edit the 2 occurences of `/var/log/opal/webservices.log` in [src/main/resources/logback-spring.xml](../blob/master/src/main/resources/logback-spring.xml)


### Start the project in Eclipse

Right click on project name -> Run As -> Maven Build...  
In the goals, enter `spring-boot:run` then click Run button.