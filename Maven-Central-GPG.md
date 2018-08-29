##### [Guide to uploading artifacts to the Central Repository](https://maven.apache.org/repository/guide-central-repository-upload.html)

The easiest way to upload another project is to use the Open Source Software Repository Hosting (OSSRH), which is an approved repository provided by Sonatype for any OSS Project that want to get their artifacts into Central Repository.

[OSSRH](https://central.sonatype.org/pages/ossrh-guide.html)

* Initial Setup
* Create a ticket with Sonatype
* Sonatype uses JIRA to manage requests.
  * [Create your JIRA account](https://issues.sonatype.org/secure/Signup!default.jspa)
  * [Create a New Project ticket](https://issues.sonatype.org/secure/CreateIssue.jspa?issuetype=21&pid=10134)
	```    
	Creating a repository for io.github.Yash-777.SeleniumWebDrivers

	Description :    Automatic management of Selenium Driver Executable's in run-time for Java.
	Which automates the required driver form cloud into your machine.

	Group Id    :    io.github.Yash-777
	Project URL :    https://github.com/Yash-777/SeleniumWebDrivers
	SCM url     :    https://github.com/Yash-777/SeleniumWebDrivers.git

	Type        :    New Project             « https://issues.sonatype.org/browse/OSSRH-42276
	io.github.yash-777 has been prepared, now user(s) Yash-777 can:
	
	Deploy snapshot artifacts into repository https://oss.sonatype.org/content/repositories/snapshots
	Deploy release artifacts into the staging repository https://oss.sonatype.org/service/local/staging/deploy/maven2
	```

[Review Requirements](https://central.sonatype.org/pages/requirements.html)
```xml
  <groupId>io.github.Yash-777</groupId>
  <artifactId>SeleniumWebDrivers</artifactId>
  <version>0.0.1-SNAPSHOT</version>
  <packaging>jar</packaging>
  
  <name>${project.groupId}:${project.artifactId}</name>
  <description>
  Automatic management of Selenium Driver Executable's in run-time for Java.
  Which automates the required driver form cloud into your machine.
  </description>
  <url>https://yash-777.github.io/SeleniumWebDrivers</url>
  <!-- License Information, Developer Information, SCM Information -->
```
**Sign Files with GPG/PGP** « [GnuPG binary releases](https://www.gnupg.org/download/l)
<br />All files deployed need to be signed with GPG/PGP and a .asc file containing the signature must be included for each file. 
	Working with PGP Signatures « https://central.sonatype.org/pages/working-with-pgp-signatures.html

```cmd
C:\Users\yashwanth.m>gpg --version
gpg (GnuPG) 2.2.8
libgcrypt 1.8.3
Copyright (C) 2018 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Home: C:/Users/yashwanth.m/AppData/Roaming/gnupg
Supported algorithms:
Pubkey: RSA, ELG, DSA, ECDH, ECDSA, EDDSA
Cipher: IDEA, 3DES, CAST5, BLOWFISH, AES, AES192, AES256, TWOFISH,
        CAMELLIA128, CAMELLIA192, CAMELLIA256
Hash: SHA1, RIPEMD160, SHA256, SHA384, SHA512, SHA224
Compression: Uncompressed, ZIP, ZLIB, BZIP2
```

Generating a Key Pair «
A key pair allows you to sign artifacts with GPG and users can subsequently validate that artifacts have been signed by you. You can generate a key with
	
```
C:\Users\yashwanth.m>gpg --gen-key
gpg (GnuPG) 2.2.8; Copyright (C) 2018 Free Software Foundation, Inc.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Note: Use "gpg --full-generate-key" for a full featured key generation dialog.

GnuPG needs to construct a user ID to identify your key.

Real name: Yashwanth
Email address: yashwanth.merugu@gmail.com
You selected this USER-ID:
	"Yashwanth <yashwanth.merugu@gmail.com>"

Change (N)ame, (E)mail, or (O)kay/(Q)uit? o

<< Enter your-jira-pwd to passphrase for gpg key>>

We need to generate a lot of random bytes. It is a good idea to perform
some other action (type on the keyboard, move the mouse, utilize the
disks) during the prime generation; this gives the random number
generator a better chance to gain enough entropy.
We need to generate a lot of random bytes. It is a good idea to perform
some other action (type on the keyboard, move the mouse, utilize the
disks) during the prime generation; this gives the random number
generator a better chance to gain enough entropy.
gpg: key ADFF18D60ABF0188 marked as ultimately trusted
gpg: directory 'C:/Users/yashwanth.m/AppData/Roaming/gnupg/openpgp-revocs.d' created
gpg: revocation certificate stored as 'C:/Users/yashwanth.m/AppData/Roaming/gnupg/openpgp-revocs.d\3C6DB3525DD164CC66B4BA9CADFF18D60ABF0188.rev'
public and secret key created and signed.

pub   rsa2048 2018-08-29 [SC] [expires: 2020-08-28]
	  3C6DB3525DD164CC66B4BA9CADFF18D60ABF0188
uid                      Yashwanth <yashwanth.merugu@gmail.com>
sub   rsa2048 2018-08-29 [E] [expires: 2020-08-28]
```



##### Deployment
Most developers find it easiest to implement a deployment procedure in order to automatically meet the component requirements. Depending on your choice of tools and approach there are many different do this.

Below is information for popular tools and approaches. Feel free to send notes about alternative approaches or corrections.

 * [Apache Maven](https://central.sonatype.org/pages/apache-maven.html)
```
	maven-compiler-plugin
 
Distribution Management and Authentication
	nexus-staging-maven-plugin
Javadoc and Sources Attachments
	maven-source-plugin
	maven-javadoc-plugin
GPG Signed Components - Using Build Tools for Signing each and every file using GPG
	maven-gpg-plugin
Nexus Staging Maven Plugin for Deployment and Release
	nexus-staging-maven-plugin
```
Commands
```
mvn clean deploy
mvn versions:set -DnewVersion=1.2.3
mvn clean deploy -P release
```

---

[Youtube Video](https://youtu.be/bxP9IuJbcDQ) and Sample [Repository link](https://github.com/nyholmniklas/arithmetic)
