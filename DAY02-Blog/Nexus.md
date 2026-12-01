Blog writing - Candidates easily get placed once you start writing blogs

Developer code is maintained in Github repository
Using Source code we build war file use maven tool
Using SonarQube code quality tool, we check static code analysis. We deploy application into Tomcat manually

Today, we discuss about Nexus which is artifactory management tool

For example, we have different artifact versions are generated 

Major.minor.patch versioning system
1.0.0
1.0.1
1.0.2
1.1.0

For dockerized applications, we don't need to backup artifactories. We need to backup the image directly.

Process:
We clone code, build code, generate sonarqube report, push into nexus and deploy into tomcat
We need Linux commands to run all trhough this manually

Using Jenkins, we can automate this entire process

===

Nexus is artifactory management tool. We store the artifactories built using the maven tool in the repositories in Nexus.
We create Snaphot repositories and Release repositories in the Nexus server

Nexus server URL's for both Snapshot and Release are updated in pom.xml file for connecting to Nexus server
In settings.xml the connection details, username and password are updated.

Port number for Nexus server - 8081
Inbound traffic should be properly opened, permissions properly configured. Nexus server should be started/up

mvn package - Artifactory created in target directory in codebase
mvn install - (includes everything from package task) + artifactory also stored in m2 repository in maven 
mvn deploy - (includes everything from package task) + gets deployed on the Nexus server if URLs and connection details properly configured










