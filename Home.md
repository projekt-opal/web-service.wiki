Welcome to the web-service wiki!

# Development

## Annotations in Eclipse

Eclipse may show errors which state, that some methods do not exist.
This may related to Annotations.

* org.dice_research.opal.webservice.model.entity.dto.DataSetDTO  
  uses the lombok.**Data** annotation
* org.dice_research.opal.webservice.model.entity.dto.SearchDTO  
  additionally uses the com.fasterxml.jackson.annotation.**JsonFormat** annotation

Resources that may help:

* https://projectlombok.org/  
  The lombok installer copies the jar file to the eclipse directory and edits eclipse.ini.  
  Note: Even with these changes, the installation was not successful for Eclipse 2020-03
* Setting up Lombok with Eclipse and Intellij  
  https://www.baeldung.com/lombok-ide
* Jackson Databind  
  https://mvnrepository.com/artifact/com.fasterxml.jackson.core/jackson-databind
* Jackson Dependency Issue in Spring Boot with Maven Build  
  https://springframework.guru/jackson-dependency-issue-spring-boot-maven/
* https://github.com/FasterXML/jackson-docs  
  https://github.com/FasterXML/jackson-databind  
  https://github.com/FasterXML/jackson-databind/wiki