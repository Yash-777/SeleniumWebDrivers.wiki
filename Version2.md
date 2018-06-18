#### [Welcome to Sonatype Help](https://help.sonatype.com/docs)
[Sonatype Learning](https://help.sonatype.com/learning?_ga=2.170665952.158561731.1529304827-944195433.1517920608)
 with [basic videos](https://help.sonatype.com/learning/repository-manager-3/repository-management-basics/repo-basics-video-library)

Nexus 
``` 
Repositories « Add « Hosted Repository

Repository ID   : sonatype-nexus-releases
Repository Name : SeleniumWebDrivers
Repository Type : hosted
Provider        : Maven2
Format          : maven2
Repository Policy : Release
```

 * [repo.maven.apache.org](https://repo.maven.apache.org/maven2/io/github/)
 * [oss.sonatype.org](https://oss.sonatype.org/content/repositories/snapshots/io/github)

----

* [maven-release-to-nexus-3-0-1-using-maven-release-plugin-is-failing](https://stackoverflow.com/questions/39150051/maven-release-to-nexus-3-0-1-using-maven-release-plugin-is-failing)

```cmd

D:\Yashwanth\D Drive\YashGt\SeleniumWebDrivers>mvn release:clean release:prepare
[INFO] Scanning for projects...
[INFO] Inspecting build with total of 1 modules...
[INFO] Installing Nexus Staging features:
[INFO]   ... total of 1 executions of maven-deploy-plugin replaced with nexus-staging-maven-plugin
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] Building io.github.Yash-777:SeleniumWebDrivers 0.0.2-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO]
[INFO] --- maven-release-plugin:2.5.3:clean (default-cli) @ SeleniumWebDrivers ---
[INFO] Cleaning up after release...
[INFO]
[INFO] --- maven-release-plugin:2.5.3:prepare (default-cli) @ SeleniumWebDrivers ---
[INFO] Verifying that there are no local modifications...
[INFO]   ignoring changes on: **\pom.xml.next, **\release.properties, **\pom.xml.branch, .gitignore, target\, docs\, **\pom.xml.tag, **\pom.xml.backup, LICENSE, **\pom.xml.releaseBackup, README.md
[INFO] Executing: cmd.exe /X /C "git rev-parse --show-toplevel"
[INFO] Working directory: D:\Yashwanth\D Drive\YashGt\SeleniumWebDrivers
[INFO] Executing: cmd.exe /X /C "git status --porcelain ."
[INFO] Working directory: D:\Yashwanth\D Drive\YashGt\SeleniumWebDrivers
[INFO] Checking dependencies and plugins for snapshots ...
What is the release version for "io.github.Yash-777:SeleniumWebDrivers"? (io.github.Yash-777:SeleniumWebDrivers) 0.0.2: : 0.0.2
What is SCM release tag or label for "io.github.Yash-777:SeleniumWebDrivers"? (io.github.Yash-777:SeleniumWebDrivers) SeleniumWebDrivers/0.0.2: : SeleniumWebDrivers-0.0.2
What is the new development version for "io.github.Yash-777:SeleniumWebDrivers"? (io.github.Yash-777:SeleniumWebDrivers) 0.0.3-SNAPSHOT: : 0.0.3
What is the new development version for "io.github.Yash-777:SeleniumWebDrivers"? (io.github.Yash-777:SeleniumWebDrivers) 0.0.3-SNAPSHOT: :
[INFO] Transforming 'io.github.Yash-777:SeleniumWebDrivers'...
[INFO] Not generating release POMs
[INFO] Executing goals 'clean verify'...
[WARNING] Maven will be executed in interactive mode, but no input stream has been configured for this MavenInvoker instance.
[INFO] [INFO] Scanning for projects...
[INFO] [INFO] Inspecting build with total of 1 modules...
[INFO] [INFO] Installing Nexus Staging features:
[INFO] [INFO]   ... total of 1 executions of maven-deploy-plugin replaced with nexus-staging-maven-plugin
[INFO] [INFO]
[INFO] [INFO] ------------------------------------------------------------------------
[INFO] [INFO] Building io.github.Yash-777:SeleniumWebDrivers 0.0.2
[INFO] [INFO] ------------------------------------------------------------------------
[INFO] Downloading: https://repo.maven.apache.org/maven2/org/apache/maven/plugins/maven-gpg-plugin/1.6/maven-gpg-plugin-1.6.pom
[INFO] 3/6 KB
[INFO] 5/6 KB
[INFO] 6/6 KB
[INFO]
[INFO] Downloaded: https://repo.maven.apache.org/maven2/org/apache/maven/plugins/maven-gpg-plugin/1.6/maven-gpg-plugin-1.6.pom (6 KB at 2.4 KB/sec)
[INFO] [INFO]
[INFO] [INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ SeleniumWebDrivers ---
[INFO] [INFO] Deleting D:\Yashwanth\D Drive\YashGt\SeleniumWebDrivers\target
[INFO] [INFO]
[INFO] [INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ SeleniumWebDrivers ---
[INFO] [INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] [INFO] skip non existing resourceDirectory D:\Yashwanth\D Drive\YashGt\SeleniumWebDrivers\src\main\resources
[INFO] [INFO]
[INFO] [INFO] --- maven-compiler-plugin:3.5.1:compile (default-compile) @ SeleniumWebDrivers ---
[INFO] [INFO] Changes detected - recompiling the module!
[INFO] [INFO] Compiling 10 source files to D:\Yashwanth\D Drive\YashGt\SeleniumWebDrivers\target\classes
[INFO] [INFO]
[INFO] [INFO] --- maven-resources-plugin:2.6:testResources (default-testResources) @ SeleniumWebDrivers ---
[INFO] [INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] [INFO] skip non existing resourceDirectory D:\Yashwanth\D Drive\YashGt\SeleniumWebDrivers\src\test\resources
[INFO] [INFO]
[INFO] [INFO] --- maven-compiler-plugin:3.5.1:testCompile (default-testCompile) @ SeleniumWebDrivers ---
[INFO] [INFO] No sources to compile
[INFO] [INFO]
[INFO] [INFO] --- maven-surefire-plugin:2.12.4:test (default-test) @ SeleniumWebDrivers ---
[INFO] [INFO] No tests to run.
[INFO] [INFO]
[INFO] [INFO] --- maven-jar-plugin:2.4:jar (default-jar) @ SeleniumWebDrivers ---
[INFO] [INFO] Building jar: D:\Yashwanth\D Drive\YashGt\SeleniumWebDrivers\target\SeleniumWebDrivers-0.0.2.jar
[INFO] [INFO]
[INFO] [INFO] >>> maven-source-plugin:3.0.1:jar (attach-sources) > generate-sources @ SeleniumWebDrivers >>>
[INFO] [INFO]
[INFO] [INFO] <<< maven-source-plugin:3.0.1:jar (attach-sources) < generate-sources @ SeleniumWebDrivers <<<
[INFO] [INFO]
[INFO] [INFO] --- maven-source-plugin:3.0.1:jar (attach-sources) @ SeleniumWebDrivers ---
[INFO] [INFO] Building jar: D:\Yashwanth\D Drive\YashGt\SeleniumWebDrivers\target\SeleniumWebDrivers-0.0.2-sources.jar
[INFO] [INFO]
[INFO] [INFO] --- maven-gpg-plugin:1.6:sign (sign-artifacts) @ SeleniumWebDrivers ---
[INFO] Downloading: https://repo.maven.apache.org/maven2/org/codehaus/plexus/plexus-interpolation/1.11/plexus-interpolation-1.11.jar
[INFO] 3/50 KB
[INFO] 5/50 KB
[INFO] 8/50 KB
[INFO] 11/50 KB
[INFO] 13/50 KB
[INFO] 14/50 KB
[INFO] 17/50 KB
[INFO] 19/50 KB
[INFO] 22/50 KB
[INFO] 25/50 KB
[INFO] 28/50 KB
[INFO] 30/50 KB
[INFO] 34/50 KB
[INFO] 38/50 KB
[INFO] 42/50 KB
[INFO] 46/50 KB
[INFO] 50/50 KB
[INFO] 50/50 KB
[INFO]
[INFO] Downloaded: https://repo.maven.apache.org/maven2/org/codehaus/plexus/plexus-interpolation/1.11/plexus-interpolation-1.11.jar (50 KB at 52.9 KB/sec)
[INFO] [INFO] ------------------------------------------------------------------------
[INFO] [INFO] BUILD FAILURE
[INFO] [INFO] ------------------------------------------------------------------------
[INFO] [INFO] Total time: 10.740 s
[INFO] [INFO] Finished at: 2018-06-18T11:55:00+05:30
[INFO] [INFO] Final Memory: 25M/267M
[INFO] [INFO] ------------------------------------------------------------------------
[INFO] [ERROR] Failed to execute goal org.apache.maven.plugins:maven-gpg-plugin:1.6:sign (sign-artifacts) on project SeleniumWebDrivers: Unable to execute gpg command: Error while executing process. Cannot run program "gpg.exe": CreateProcess error=2, The system cannot find the file specified -> [Help 1]
[INFO] [ERROR]
[INFO] [ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[INFO] [ERROR] Re-run Maven using the -X switch to enable full debug logging.
[INFO] [ERROR]
[INFO] [ERROR] For more information about the errors and possible solutions, please read the following articles:
[INFO] [ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoExecutionException
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 01:27 min
[INFO] Finished at: 2018-06-18T11:55:00+05:30
[INFO] Final Memory: 18M/220M
[INFO] ------------------------------------------------------------------------
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-release-plugin:2.5.3:prepare (default-cli) on project SeleniumWebDrivers: Maven execution failed, exit code: '1' -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoExecutionException
```