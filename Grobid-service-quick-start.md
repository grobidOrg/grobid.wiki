-
## Download grobid from github
Clone source code from github:
> git clone https://github.com/grobid/grobid.git

Or download directly the zip file:
> https://github.com/grobid/grobid/zipball/master

## Build the project
In the main directory:
> mvn clean install

If you get an error (typically: "Caused by: org.apache.maven.plugin.MojoFailureException: There are test failures. Please refer to /path/to/grobid/grobid-core/target/surefire-reports for the individual test results."), try compiling  with:
> mvn -Dmaven.test.skip=true clean install

or:

> mvn -DskipTests=true clean install

## Lauch the server
Go in grobid-service directory:
> cd grobid-service

Run the following comand:
> mvn jetty:run-war

## Test grobid
The welcome page is: 
> http://localhost:8080

## Administration / Password

A password is required to access the administration page. To learn which is the default password and how to configure it [see here](https://github.com/kermitt2/grobid/wiki/RESTful-services-password)
