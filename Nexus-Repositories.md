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

This is the configuration file for Maven. It can be specified at two levels:

 1) User Level. This settings.xml file provides configuration for a single user,
               and is normally provided in ${user.home}/.m2/settings.xml.

 2) Global Level. This settings.xml file provides configuration for all Maven
               users on a machine (assuming they're all using the same Maven
               installation). It's normally provided in ${maven.home}/conf/settings.xml.

#### [Configuring Apache Maven](http://books.sonatype.com/nexus-book/3.0/reference/maven.html#maven-sect-single-group)
 
Global Level
<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
« ${maven.home}/[conf/settings.xml](https://github.com/sonatype/nexus-book-examples/blob/master/maven/apache-maven/conf/settings.xml)
<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
« D:\Yashwanth\D Drive\Apache\apache-maven-3.3.9\conf\settings.xml

References : http://repo1.maven.org/maven2/
 * https://gist.github.com/ozkansari/5882919
 * https://github.com/att/deploymentpipeline

```xml
<?xml version="1.0" encoding="UTF-8"?>

<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
  <!-- servers
   | This is a list of authentication profiles, keyed by the server-id used within the system.
   | Authentication profiles can be used whenever maven must make a connection to a remote server.
   |-->
  <servers>
    <!-- server
     | Specifies the authentication information to use when connecting to a particular server, identified by
     | a unique name within the system (referred to by the 'id' attribute below).
     |
    <server>
      <id>nexus - deploymentRepo id created local repo to push [SeleniumWebDrivers]</id>
      <username>repouser</username>
      <password>repopwd</password>
    </server>
    -->

	<server>
      <id>SeleniumWebDrivers</id>
      <username>admin</username>
      <password>admin123</password>
    </server>
	<server>
		<id>sonatype-nexus-releases</id> <!-- distributionManagement « sonatype-nexus-releases -->
		<username>admin</username>
		<password>admin123</password>
	</server>
	<server>
		<id>sonatype-nexus-snapshot</id> <!-- distributionManagement « sonatype-nexus-snapshot -->
		<username>admin</username>
		<password>admin123</password>
	</server>
  </servers>

  <!-- mirrors
   | This is a list of mirrors to be used in downloading artifacts from remote repositories.
   |-->
  <mirrors>
    <!-- mirror
     | Specifies a repository mirror site to use instead of a given repository. The repository that
     | this mirror serves has an ID that matches the mirrorOf element of this mirror. IDs are used
     | for inheritance and direct lookup purposes, and must be unique across the set of mirrors.
     |
    <mirror>
      <id>mirrorId</id>
      <mirrorOf>repositoryId</mirrorOf>
      <name>Human Readable Name for this Mirror.</name>
      <url>http://my.repository.com/repo/path</url>
    </mirror>
     -->
  </mirrors>
	<profile>

      <id>nexus</id>
      <!--Enable snapshots for the built in central repo to direct -->
      <!--all requests to nexus via the mirror -->
      <repositories>
        <repository>
          <id>central</id>
          <name>Maven Central</name>
		  <url>http://central.maven.org/maven2</url>
          <releases><enabled>true</enabled></releases>
          <snapshots><enabled>true</enabled></snapshots>
        </repository>
      </repositories>
     <pluginRepositories>
        <pluginRepository>
          <id>central</id>
          <name>Maven Central</name>
		  <url>http://central.maven.org/maven2</url>
          <releases><enabled>true</enabled></releases>
          <snapshots><enabled>true</enabled></snapshots>
        </pluginRepository>
      </pluginRepositories>
    </profile>
  <activeProfiles>
    <!--make the profile active all the time -->
    <activeProfile>nexus</activeProfile>
  </activeProfiles>
  
</settings>

```
 * id: This is the ID of the server (not of the user to login as) that matches the id element of the repository/mirror that Maven tries to connect to.
 * username, password: These elements appear as a pair denoting the login and password required to authenticate to this server.

Servers<br />
The repositories for download and deployment are defined by the repositories and distributionManagement elements of the POM. However, certain settings such as username and password should not be distributed along with the pom.xml. This type of information should exist on the build server in the settings.xml.
 