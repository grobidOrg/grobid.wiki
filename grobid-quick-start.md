# Download grobid from github
> git clone https://github.com/grobid/grobid.git
or download directly the zip file:
> https://github.com/grobid/grobid/zipball/master

# Build the project
In the main directory:
> mvn clean install

# Deploy grobid
Copy the war generated in grobid-service/target in the deployment directory of your server (i.e: webapps for tomcat)

# Test grobid
The welcome page is: 
> http://localhost:8080/grobid-service/grobid
