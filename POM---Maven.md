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

```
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

