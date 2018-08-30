Central Repository URLs:
> * https://oss.sonatype.org/content/repositories/snapshots
> * 


SonaType Issues:

 * [[ERROR] Remote staging finished with a failure: Staging rules failure!](https://issues.sonatype.org/browse/OSSRH-33909)
 * [Cannot release the new code. Blocking by Event: Failed: Repository Writable](https://issues.sonatype.org/browse/OSSRH-34782)

---

#### Nexus connection problem to URL [https://oss.sonatype.org/ ]: 401 - Unauthorized

[JIRA Issue](https://issues.sonatype.org/browse/OSSRH-33456?focusedCommentId=424699&page=com.atlassian.jira.plugin.system.issuetabpanels%3Acomment-tabpanel#comment-424699) One thing to check is if you have any special characters in your password that might need to be escaped in your settings.xml. One way to see if that's the problem is to temporarily change your password to a simpler one.

---

#### No public key: Key with id: (adff18d60abf0188) was not able to be located on http://keys.gnupg.net:11371/;. Upload your public key and try the operation again.

```
[ERROR] Nexus Staging Rules Failure Report
[ERROR] ==================================
[ERROR]
[ERROR] Repository "iogithubyash-777-1002" failures
[ERROR]   Rule "signature-staging" failures
[ERROR]     * No public key: Key with id: (adff18d60abf0188) was not able to be located on
http://keyserver.ubuntu.com:11371.
http://keys.gnupg.net:11371
http://pool.sks-keyservers.net:11371/

OpenPGP Public Key Server « https://hkps.pool.sks-keyservers.net/

 Upload your public key and try the operation again.
```
Signing server keys:
```
C:\Users\yashwanth.m>gpg --keyserver hkp://pool.sks-keyservers.net --send-keys ADFF18D60ABF0188
gpg: sending key ADFF18D60ABF0188 to hkp://pool.sks-keyservers.net

C:\Users\yashwanth.m>gpg --keyserver hkp://pool.sks-keyservers.net --recv-keys ADFF18D60ABF0188
gpg: key ADFF18D60ABF0188: "Yashwanth <yashwanth.merugu@gmail.com>" not changed
gpg: Total number processed: 1
gpg:              unchanged: 1

D:\Yashwanth\SeleniumWebDrivers>mvn org.sonatype.plugins:nexus-m2settings-maven-plugin:download
```

---

#### Nexus Staging Rule "RepositoryWritePolicy" failures

```
D:\Yashwanth\D Drive\YashGt\SeleniumWebDrivers>mvn clean deploy
[INFO] Scanning for projects...
[INFO] Inspecting build with total of 1 modules...
[INFO] Installing Nexus Staging features:
[INFO]   ... total of 1 executions of maven-deploy-plugin replaced with nexus-staging-maven-plugin
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] Building io.github.Yash-777:SeleniumWebDrivers 1.0.0
[INFO] ------------------------------------------------------------------------
[INFO]

[INFO]
[INFO] --- nexus-staging-maven-plugin:1.6.7:deploy (injected-nexus-deploy) @ SeleniumWebDrivers ---
[INFO] Performing local staging (local stagingDirectory="D:\Yashwanth\D Drive\YashGt\SeleniumWebDrivers\target\nexus-staging\staging")...
[INFO]  + Using server credentials "sonatype-nexus-staging" from Maven settings.
[INFO]  * Connected to Nexus at https://oss.sonatype.org:443/, is version 2.14.9-01 and edition "Professional"
[INFO]  * Using staging profile ID "662745379867b0" (matched by Nexus).

[INFO] Performing remote staging...
[INFO]
[INFO]  * Remote staging into staging profile ID "662745379867b0"
[INFO]  * Created staging repository with ID "iogithubyash-777-1006".
[INFO]  * Staging repository at https://oss.sonatype.org:443/service/local/staging/deployByRepositoryId/iogithubyash-777-1006
[INFO]  * Uploading locally staged artifacts to profile io.github.Yash-777
Uploading: https://oss.sonatype.org:443/service/local/staging/deployByRepositoryId/iogithubyash-777-1006/io/github/Yash-777/SeleniumWebDrivers/1.0.0/SeleniumWebDrivers-1.0.0-javadoc.jar.asc
Uploaded: https://oss.sonatype.org:443/service/local/staging/deployByRepositoryId/iogithubyash-777-1006/io/github/Yash-777/SeleniumWebDrivers/1.0.0/SeleniumWebDrivers-1.0.0-javadoc.jar.asc (499 B at 0.1 KB/sec)
Downloading: https://oss.sonatype.org:443/service/local/staging/deployByRepositoryId/iogithubyash-777-1006/io/github/Yash-777/SeleniumWebDrivers/maven-metadata.xml

[INFO]  * Upload of locally staged artifacts finished.
[INFO]  * Closing staging repository with ID "iogithubyash-777-1006".

Waiting for operation to complete...
............

[INFO] Remote staged 1 repositories, finished with success.
[INFO] Remote staging repositories are being released...

Waiting for operation to complete...
................

[INFO] Remote staging repositories released.
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 07:02 min
[INFO] Finished at: 2018-08-30T15:30:47+05:30
[INFO] Final Memory: 33M/252M
[INFO] ------------------------------------------------------------------------
```

Maven re running

```
D:\Yashwanth\D Drive\YashGt\SeleniumWebDrivers>mvn clean deploy
[INFO] Scanning for projects...
[INFO] Inspecting build with total of 1 modules...
[INFO] Installing Nexus Staging features:
[INFO]   ... total of 1 executions of maven-deploy-plugin replaced with nexus-staging-maven-plugin
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] Building io.github.Yash-777:SeleniumWebDrivers 1.0.0
[INFO] ------------------------------------------------------------------------
[INFO]

[INFO] --- nexus-staging-maven-plugin:1.6.7:deploy (injected-nexus-deploy) @ SeleniumWebDrivers ---
[INFO] Performing local staging (local stagingDirectory="D:\Yashwanth\D Drive\YashGt\SeleniumWebDrivers\target\nexus-staging\staging")...
[INFO]  + Using server credentials "sonatype-nexus-staging" from Maven settings.
[INFO]  * Connected to Nexus at https://oss.sonatype.org:443/, is version 2.14.9-01 and edition "Professional"
[INFO]  * Using staging profile ID "662745379867b0" (matched by Nexus).

[INFO] Performing remote staging...
[INFO]
[INFO]  * Remote staging into staging profile ID "662745379867b0"
[INFO]  * Created staging repository with ID "iogithubyash-777-1007".
[INFO]  * Staging repository at https://oss.sonatype.org:443/service/local/staging/deployByRepositoryId/iogithubyash-777-1007
[INFO]  * Uploading locally staged artifacts to profile io.github.Yash-777
Uploading: https://oss.sonatype.org:443/service/local/staging/deployByRepositoryId/iogithubyash-777-1007/io/github/Yash-777/SeleniumWebDrivers/1.0.0/SeleniumWebDrivers-1.0.0-javadoc.jar.asc
Uploaded: https://oss.sonatype.org:443/service/local/staging/deployByRepositoryId/iogithubyash-777-1007/io/github/Yash-777/SeleniumWebDrivers/1.0.0/SeleniumWebDrivers-1.0.0-javadoc.jar.asc (499 B at 0.5 KB/sec)
Downloading: https://oss.sonatype.org:443/service/local/staging/deployByRepositoryId/iogithubyash-777-1007/io/github/Yash-777/SeleniumWebDrivers/maven-metadata.xml

[INFO]  * Upload of locally staged artifacts finished.
[INFO]  * Closing staging repository with ID "iogithubyash-777-1007".

Waiting for operation to complete...
........

[INFO] Remote staged 1 repositories, finished with success.
[INFO] Remote staging repositories are being released...

Waiting for operation to complete...
.......

[ERROR]
[ERROR] Nexus Staging Rules Failure Report
[ERROR] ==================================
[ERROR]
[ERROR] Repository "iogithubyash-777-1007" failures
[ERROR]   Rule "RepositoryWritePolicy" failures
[ERROR]     * Artifact updating: Repository ='releases:Releases' does not allow updating artifact='/io/github/Yash-777/SeleniumWebDrivers/1.0.0/SeleniumWebDrivers-1.0.0.pom'
[ERROR]     * Artifact updating: Repository ='releases:Releases' does not allow updating artifact='/io/github/Yash-777/SeleniumWebDrivers/1.0.0/SeleniumWebDrivers-1.0.0-javadoc.jar'
[ERROR]     * Artifact updating: Repository ='releases:Releases' does not allow updating artifact='/io/github/Yash-777/SeleniumWebDrivers/1.0.0/SeleniumWebDrivers-1.0.0.jar'
[ERROR]     * Artifact updating: Repository ='releases:Releases' does not allow updating artifact='/io/github/Yash-777/SeleniumWebDrivers/1.0.0/SeleniumWebDrivers-1.0.0-sources.jar'
[ERROR]
[ERROR]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 01:38 min
[INFO] Finished at: 2018-08-30T15:47:20+05:30
[INFO] Final Memory: 34M/305M
[INFO] ------------------------------------------------------------------------
[ERROR] Failed to execute goal org.sonatype.plugins:nexus-staging-maven-plugin:1.6.7:deploy (injected-nexus-deploy) on project SeleniumWebDrivers: Could not perform action: there are failing staging rules! Staging rules failure! -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoExecutionException
```