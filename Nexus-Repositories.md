##### [Sonatype Nexus Repositories](https://oss.sonatype.org/content/repositories/snapshots/io/github/)

 * [The Central Repository Requirements](http://central.sonatype.org/pages/requirements.html)
 * [How to create and release a jar to maven central](http://blog.javafortesters.com/2016/10/how-to-create-and-release-jar-to-maven.html)

##### Nexus Professional [2.14.7-01]

[Sonatype Support Login](https://support-sso.sonatype.com/login.jsp)

C:\Program Files\nexus-2.14.7-01\conf\ nexus.properties
```properties
# Sonatype Nexus « This is the most basic configuration of Nexus.
# Jetty section
application-port=8081
application-host=0.0.0.0
nexus-webapp=${bundleBasedir}/nexus
nexus-webapp-context-path=/nexus
# Nexus section
nexus-work=${bundleBasedir}/../sonatype-work/nexus
runtime=${bundleBasedir}/nexus/WEB-INF
# orientdb buffer size in megabytes
storage.diskCache.bufferSize=4096
```

Based on platform and bit version select the folder.
```
C:\Program Files\nexus-2.14.7-01\bin\jsw\windows-x86-64 
```

CMD – run as administrator.

```cmd
C:\Program Files\nexus-2.14.7-01\bin\jsw\windows-x86-64>install-nexus.bat
wrapper  | CreateService failed - The specified service already exists. (0x431)
Press any key to continue . . .

C:\Program Files\nexus-2.14.7-01\bin\jsw\windows-x86-64>start-nexus.bat
wrapper  | Starting the nexus service...
wrapper  | Waiting to start...

 

wrapper  | Waiting to start...
wrapper  | nexus started.
```

C:\Program Files\sonatype-work\nexus
<br />This is the default work folder used for Sonatype Applications. The location of the individual work folders may be overridden using environment variables. For example, the Nexus work location can be defined with PLEXUS_NEXUS_WORK. If it is not defined, then this default is used. Make sure the applications have read+write permissions to this folder.

Nexus Repository Manager OSS « http://localhost:8081/nexus/#welcome

> Note: The "repositoryId" parameter is not a Nexus repository ID, it is the ID of a server section in your settings.xml file which has then credentials needed for deployment.

[Quick Overview](http://maven.apache.org/settings.html)
<br />The settings element in the settings.xml file contains elements used to define values which configure Maven execution in various ways, like the pom.xml, but should not be bundled to any specific project, or distributed to an audience. These include values such as the local repository location, alternate remote repository servers, and authentication information.

There are two locations where a settings.xml file may live:
 * The Maven install: ${maven.home}/conf/settings.xml
 * A user’s install: ${user.home}/.m2/settings.xml

D:\Yashwanth\D Drive\Apache\apache-maven-3.3.9

```xml
<servers>
...
  <server>
      <id>nexus - deploymentRepo id created local repo to push [SeleniumWebDrivers]</id>
      <username>deployment [admin]</username>
      <password>deployment123 [admin123]</password>
    </server>
  </servers>
```
 * id: This is the ID of the server (not of the user to login as) that matches the id element of the repository/mirror that Maven tries to connect to.
 * username, password: These elements appear as a pair denoting the login and password required to authenticate to this server.

Servers<br />
The repositories for download and deployment are defined by the repositories and distributionManagement elements of the POM. However, certain settings such as username and password should not be distributed along with the pom.xml. This type of information should exist on the build server in the settings.xml.
 