```
https://oss.sonatype.org/content/repositories/snapshots/<groupId>/<artifactId>
    /<version>/<artifactId>-<version>-<inceptionYear.Month.Date>.TimeZone.pom
    
https://oss.sonatype.org/content/repositories/snapshots/io/github/Yash-777/SeleniumWebDrivers
	/1.0.0-SNAPSHOT/SeleniumWebDrivers-1.0.0-20180830.125735-1.pom

------------

    <dependency>
      <groupId>io.github.Yash-777</groupId>
      <artifactId>SeleniumWebDrivers</artifactId>
      <version>1.0.0-SNAPSHOT</version>
        <!--
        <scope>system</scope>
        <systemPath>${project.basedir}/lib/SeleniumWebDrivers.jar</systemPath>
        -->
    </dependency>
```

----

Cloud Driver URL Formats «
	http://selenium-release.storage.googleapis.com/
		2.39/IEDriverServer_Win32_2.39.0.zip
		2.39/IEDriverServer_x64_2.39.0.zip
	
	https://github.com/mozilla/geckodriver/releases/
	v0.19.1
		geckodriver-v0.19.1-linux32.tar.gz
		geckodriver-v0.19.1-linux64.tar.gz
		geckodriver-v0.19.1-macos.tar.gz
		geckodriver-v0.19.1-win32.zip
		geckodriver-v0.19.1-win64.zip
	 
	http://chromedriver.storage.googleapis.com/index.html?path=2.15/
		chromedriver_linux32.zip
		chromedriver_linux64.zip
		chromedriver_mac32.zip
		chromedriver_win32.zip
		
	https://github.com/operasoftware/operachromiumdriver/releases
	2.33
		operadriver_linux64.zip
		operadriver_mac64.zip
		operadriver_win32.zip
		operadriver_win64.zip
================

https://github.com/bonigarcia/webdrivermanager


https://maven.apache.org/guides/mini/guide-central-repository-upload.html

Selenium is a popular, open source browser automation tool set. 

Note: Ghost Inspector may remove or convert unnecessary steps.
For instance, commands like waitForPageToLoad and waitForElementPresent are 
not necessary with Ghost Inspector, because these are applied automatically between each step.

Jar File in POM
<dependencies>
	<dependency>
	  <groupId>com.github.Yash-777</groupId>
	  <artifactId>SeleniumWebDrivers</artifactId>
	  <version>0.0.1-SNAPSHOT</version>
	    <scope>system</scope>
	    <systemPath>E://SeleniumWebDrivers.jar</systemPath>
	</dependency>
</dependencies>

	
ChromeDriver

	v2.35 (2018-01-10) v62-64
	v2.34 (2017-12-10) v61-63
	v2.33 (2017-10-03) v60-62
	v2.32 (2017-08-30) v59-61
	v2.31 (2017-07-21) v58-60
	v2.30 (2017-06-07) v58-60
	v2.29 (2017-04-04) v56-58
	v2.28 (2017-03-09) v55-57
	v2.27 (2016-12-23) v54-56
	v2.26 (2016-12-09) v53-55
	v2.25 (2016-10-25) v53-55
	v2.24 (2016-09-09) v52-54
	v2.23 (2016-08-04) v51-53
	v2.22 (2016-06-06) v49-52
	v2.21 (2016-01-28) v46-50
	v2.20 (2015-10-08) v43-48
	v2.19 (2015-08-28) v43-47
	v2.18 (2015-08-19) v43-46
	v2.16 (2015-06-08) v42-45
	v2.15 (2015-03-26) v40-43
	v2.14 (2015-01-28) v39-42
	v2.13 (2014-12-10) v38-41
	v2.12 (2014-10-27) v36-40