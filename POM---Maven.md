 * [Introduction to the Build Lifecycle](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html)
 * [Introduction to the Standard Directory Layout](https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html)
 
 * [Configuring the Output Location with custom File Name](http://maven.apache.org/surefire/maven-surefire-report-plugin/examples/report-custom-location.html)
```xml
<configuration>
  <outputDirectory>${project.build.directory}/output</outputDirectory>
  <outputName>desired_name</outputName>
</configuration>
``
 
 * [CONFIGURING DEFAULT GOAL IN MAVEN 3](http://www.adam-bien.com/roller/abien/entry/configuring_default_goal_in_maven)
 
```xml
<build>
	<defaultGoal>clean install</defaultGoal>
</build>
```
 * [Creating a JAR](https://maven.apache.org/plugins/maven-jar-plugin/examples/create-test-jar.html)
[Example](https://stackoverflow.com/a/4757448/5081877)


```xml
<build>
<finalName>JarFileName</finalName>
<defaultGoal>clean jar:test-jar</defaultGoal>
<plugins>
  ...
  <plugin>
	<groupId>org.apache.maven.plugins</groupId>
	<artifactId>maven-jar-plugin</artifactId>
	<version>3.1.0</version>
	<executions>
	  <execution>
		<goals>
		  <goal>test-jar</goal>
		</goals>
	  </execution>
	</executions>
  </plugin>
  ...
</plugins>
</build>
```

 * [Creating an Executable JAR using Assembly Plugin](https://maven.apache.org/plugins/maven-assembly-plugin/usage.html)
In most cases, you'll want to make sure your assemblies are created as part of your normal build process. This ensures the assembly archives are made available for installation and deployment, and that they are created during the release of your project. This is handled by the `assembly:single` goal.
<br />
To bind the single goal to a project's build lifecycle, you can add this configuration (assuming you're using the `jar-with-dependencies` prefabricated descriptor):

```xml
<build>
<finalName>ExecutableJarFileName</finalName>
<defaultGoal>clean package assembly:single</defaultGoal>
<plugins>
  ...
  <plugin>
	<!-- NOTE: We don't need a groupId specification because the group is
		 org.apache.maven.plugins ...which is assumed by default.  -->
	<artifactId>maven-assembly-plugin</artifactId>
	<version>3.1.0</version>
	<configuration>
	  <descriptorRefs>
		<descriptorRef>jar-with-dependencies</descriptorRef>
	  </descriptorRefs>
	  
	  <archive>
		<manifest>
		  <mainClass>org.sample.App</mainClass>
		</manifest>
	  </archive>
	</configuration>
	<executions>
	  <execution>
		<id>make-assembly</id> <!-- this is used for inheritance merges -->
		<phase>package</phase> <!-- bind to the packaging phase -->
		<goals>
		  <goal>single</goal>
		</goals>
	  </execution>
	</executions>
  </plugin>
  ...
</plugins>
</build>
```
When this build completes, you should see a file in the target directory with a name similar to the following:
```
target/ExecutableJarFileName-1.0-SNAPSHOT-jar-with-dependencies.jar
```
Notice the artifact classifier, between the end of the version and the beginning of the file extension, jar-with-dependencies. This is the id of the assembly descriptor used to create this artifact.

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <!-- The Central Repository Requirements « http://central.sonatype.org/pages/requirements.html -->
  <!-- Project Coordinates -->
  <groupId>io.github.Yash-777</groupId>
  <artifactId>SeleniumWebDrivers</artifactId>
  <version>0.0.1-SNAPSHOT</version>
  <packaging>jar</packaging>
  <!-- Project Name, Description and URL - ${project.groupId}:${project.artifactId} -->
  <name>SeleniumWebDrivers</name>
  <description>
  Automatic management of Selenium Driver Executable's in run-time for Java.
  Which automates the required driver form cloud into your machine.
  </description>
  <url>https://yash-777.github.io/SeleniumWebDrivers</url>
  <inceptionYear>2018</inceptionYear>
  <!-- Organization -->
  <organization>
    <url>https://yash-777.github.io/SeleniumWebDrivers/</url>
    <name>GitHub OpenSource</name>
  </organization>
  <!-- License Information
     
     APPLY THE APACHE LICENSE TO YOUR WORK « http://www.apache.org/licenses/LICENSE-2.0#apply
     Maven SCM « https://maven.apache.org/scm/index.html
           SCM Implementation: Git « https://maven.apache.org/scm/git.html -->
  <licenses>
    <license>
      <name>The Apache License, Version 2.0</name>
      <url>http://www.apache.org/licenses/LICENSE-2.0</url>
      <distribution>repo</distribution>
    </license>
  </licenses>
  <!-- Developer Information -->
  <developers>
    <developer>
      <id>Yash-777</id>
      <name>Yashwanth</name>
      <email>yashwanth.merugu@gmail.com</email>
      <url>http://Yash-777.github.io</url>
      <organization>N/A</organization>
      <organizationUrl>N/A</organizationUrl>
      <roles>
        <role>developer</role>
      </roles>
      <timezone>+5</timezone>
    </developer>
  </developers>
  <!-- SCM Information
  https://oss.sonatype.org/#AboutNexus
  https://support.sonatype.com/hc/en-us/articles/213465818-How-can-I-programmatically-upload-an-artifact-into-Nexus-2-
  https://stackoverflow.com/questions/8414008/how-to-deploy-my-artifact-on-to-my-nexus
  -->
  <scm>
    <url>https://github.com/Yash-777/SeleniumWebDrivers</url>
    <connection>scm:git:git://github.com/Yash-777/SeleniumWebDrivers.git</connection>
    <developerConnection>scm:git:git@github.com:Yash-777/SeleniumWebDrivers.git</developerConnection>
    <tag>0.0.1</tag>
  </scm>
  <issueManagement>
      <system>GitHub Issues</system>
      <url>https://github.com/Yash-777/SeleniumWebDrivers/issues</url>
  </issueManagement>
    <!-- [ https://github.com/sonatype/nexus-book-examples/blob/master/maven/simple-project/pom.xml ]
  Deployment to a repository is configured in the pom.xml for the respective project in the
  distributionManagement section.
  http://books.sonatype.com/nexus-book/3.0/reference/maven.html#maven-sect-single-group
  Nexus Repository Manager Examples « https://github.com/sonatype/nexus-book-examples
  
  https://stackoverflow.com/questions/5308079/why-maven-settings-xml-file-is-not-there
  http://maven.apache.org/pom.html#Distribution_Management
  
  http://maven.apache.org/settings.html
  https://github.com/sonatype/nexus-book-examples/blob/master/maven/settings/settings.xml
  
  http://www.vineetmanohar.com/2010/06/getting-started-with-nexus-maven-repo-manager/
  -->
  <distributionManagement>
    <!-- Free in OSS Version « https://www.sonatype.com/nexus-repository-sonatype 
    https://blog.sonatype.com/2009/11/nexus-as-open-source-infrastructure-user-sign-up/ -->
    <repository>
        <id>sonatype-nexus-releases</id>
        <name>Sonatype Nexus Staging Repository</name>
        <url>https://oss.sonatype.org/service/local/staging/deploy/maven2/</url>
    </repository>
    <!-- Publish the versioned releases here --> 
    <snapshotRepository>
        <id>sonatype-nexus-snapshot</id>
        <name>Sonatype Nexus Snapshot Repository</name>
        <url>https://oss.sonatype.org/content/repositories/snapshots</url>
    </snapshotRepository>
  </distributionManagement>
  <properties>
    <commons-lang3>3.4</commons-lang3>
    <seleniumVersion>2.53.0</seleniumVersion>
    
    <google.gson>2.8.0</google.gson>
    <commons-io>2.5</commons-io>
    <commons-compress>1.14</commons-compress>
    <jarchivelib>0.7.1</jarchivelib>
    
    <!-- Build « https://mvnrepository.com/artifact/org.apache.maven.plugins/ -->
    <maven-compiler-plugin.version>3.5.1</maven-compiler-plugin.version>
    <maven-source-plugin.version>3.0.1</maven-source-plugin.version>
    <maven-release-plugin.version>2.5.1</maven-release-plugin.version>
    <maven-surefire-plugin.version>2.19.1</maven-surefire-plugin.version>
    <maven-gpg-plugin.version>1.6</maven-gpg-plugin.version>
    <jacoco-maven-plugin.version>0.7.9</jacoco-maven-plugin.version>
    
    <!--  Java 7  -->
    <java.version>1.7</java.version>
    <maven.compiler.target>${java.version}</maven.compiler.target>
    <maven.compiler.source>${java.version}</maven.compiler.source>
    
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  </properties>
  
  <dependencies>
	<!--
	<dependency>
		<groupId>org.apache.commons</groupId>
		<artifactId>commons-lang3</artifactId>
		<version>${commons-lang3}</version>
	</dependency>
	
	<dependency>
		<groupId>org.seleniumhq.selenium</groupId>
		<artifactId>selenium-server</artifactId>
		<version>${seleniumVersion}</version>
	</dependency> -->
	
	<dependency>
		<groupId>commons-io</groupId>
		<artifactId>commons-io</artifactId>
		<version>${commons-io}</version>
	</dependency>
	<!-- https://mvnrepository.com/artifact/org.apache.commons/commons-compress -->
	<dependency>
		<groupId>org.apache.commons</groupId>
		<artifactId>commons-compress</artifactId>
		<version>${commons-compress}</version>
	</dependency>
	<dependency>
		<groupId>org.rauschig</groupId>
		<artifactId>jarchivelib</artifactId>
		<version>${jarchivelib}</version>
		<scope>compile</scope>
	</dependency>
	
	<!-- GSON « com.google.code.gson/gson -->
	<dependency>
		<groupId>com.google.code.gson</groupId>
		<artifactId>gson</artifactId>
		<version>${google.gson}</version>
	</dependency>
  </dependencies>
  
  <build>
    <sourceDirectory>src</sourceDirectory>
    <plugins>
      <plugin>
         <groupId>org.apache.maven.plugins</groupId>
         <artifactId>maven-compiler-plugin</artifactId>
         <version>${maven-compiler-plugin.version}</version>
         <configuration>
           <source>${maven.compiler.source}</source>
           <target>${maven.compiler.target}</target>
         </configuration>
      </plugin>
      <plugin>
         <groupId>org.apache.maven.plugins</groupId>
         <artifactId>maven-source-plugin</artifactId>
         <version>${maven-source-plugin.version}</version>
         <executions>
           <execution>
             <id>attach-sources</id>
             <goals>
               <goal>jar</goal>
               
             </goals>
           </execution>
         </executions>
      </plugin>
      <plugin>
         <groupId>org.apache.maven.plugins</groupId>
         <artifactId>maven-release-plugin</artifactId>
         <version>${maven-release-plugin.version}</version>
      </plugin>
      <plugin>
         <groupId>org.apache.maven.plugins</groupId>
         <artifactId>maven-surefire-plugin</artifactId>
         <version>${maven-surefire-plugin.version}</version>
         <executions>
           <execution>
             <id>default-test</id>
             <phase>test</phase>
             <goals>
               <goal>test</goal>
             </goals>
           </execution>
         </executions>
      </plugin>
      <plugin>
         <groupId>org.jacoco</groupId>
         <artifactId>jacoco-maven-plugin</artifactId>
         <version>${jacoco-maven-plugin.version}</version>
         <executions>
            <execution>
               <id>prepare-agent</id>
               <goals>
                   <goal>prepare-agent</goal>
               </goals>
            </execution>
            <execution>
               <id>report</id>
               <phase>prepare-package</phase>
               <goals>
                  <goal>report</goal>
               </goals>
               <configuration>
                  <outputDirectory>${project.build.directory}/jacoco</outputDirectory>
               </configuration>
            </execution>
         </executions>
      </plugin>
      <!-- <plugin>
        <groupId>org.sonatype.plugins</groupId>
        <artifactId>nexus-staging-maven-plugin</artifactId>
        <version>1.6.7</version>
        <extensions>true</extensions>
        <configuration>
          <serverId>ossrh</serverId>
          <nexusUrl>https://oss.sonatype.org/</nexusUrl>
          <autoReleaseAfterClose>true</autoReleaseAfterClose>
        </configuration>
      </plugin> -->
    </plugins>
  </build>
  
  <profiles>
	<profile>
		<id>release-sign-artifacts</id>
		<activation>
			<property>
				<name>performRelease</name>
				<value>true</value>
			</property>
		</activation>
		<build>
			<plugins>
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-release-plugin</artifactId>
				<version>${maven-release-plugin.version}</version>
				<configuration>
					<checkModificationExcludes>
						<checkModificationExclude>pom.xml</checkModificationExclude>
						<checkModificationExclude>target/</checkModificationExclude>
						<checkModificationExclude>docs/</checkModificationExclude>
						<checkModificationExclude>.gitignore</checkModificationExclude>
						<checkModificationExclude>README.md</checkModificationExclude>
						<checkModificationExclude>LICENSE</checkModificationExclude>
						<checkModificationExclude>_config.yml</checkModificationExclude>
					</checkModificationExcludes>
				</configuration>
			</plugin>
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-gpg-plugin</artifactId>
				<version>${maven-gpg-plugin.version}</version>
				<configuration>
					<passphrase>${gpg.passphrase}</passphrase>
				</configuration>
				<executions>
					<execution>
						<id>sign-artifacts</id>
						<phase>verify</phase>
						<goals>
							<goal>sign</goal>
						</goals>
					</execution>
				</executions>
			</plugin>
			</plugins>
		</build>
	</profile>
  </profiles>

</project>
```