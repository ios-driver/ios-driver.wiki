### Tested software
- OS: MacOS X, 10.10.1 or 10.10.2
- Java: 1.7 or 1.8
- xCode: 6.1
- IntelliJ Community Edition (https://www.jetbrains.com/idea/download/)
- Maven

How to install Maven:
- Install Homebrew 
         `ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
- Install Maven:
         `brew install maven`

### How to install IOS-driver environment
1. Clone the IOS-driver repository
Open the terminal, then run this command:

    `git clone https://github.com/ios-driver/ios-driver.git`

  Go to cloned IOS-driver folder and run:

   `git submodule init`

   `git submodule update`

   `export JAVA_HOME=$(/usr/libexec/java_home -v 1.7+)`

   `export MAVEN_OPTS="-Xss10m -Xms512m -Xmx512m"`

2. Install IOS-driver
Still in cloned IOS-driver folder. Run:

    `mvn package -DskipTests=true`

    `java -jar server/target/ios-server-standalone-*-with-dependencies.jar` -port 5555

   (You can go into server/target/ to get a exact name of the file)

3. Confirm the server is running:

   In a browser: http://localhost:5555/wd/hub/status

### Setting up an development environment (IntelliJ) ###

   In IntelliJ

   * Open the existed project 
   * navigate to the root folder where you clone ios-driver repository
   * open the root folder

Set up SDK:
   * Right click root folder of ios-driver project in navigation window > click ‘Open Module Settings F4’
   * In the Project Structure Window, on the left side, click ‘SDKs’
   * Press ‘+’, under ‘Add new SDK’, select ‘JDKs’

   It should default to /Library/Java/JavaVirtualMachines/jdk1.x.x_xx.jdk/Contents/Home (ex: jdk1.7.0.51.jdk)
   If a notification pops up with auto-import, select ‘enable auto-import’

Set up to run the server in IntelliJ:
   * click ‘run’ > ‘edit configurations’
   * In Run/Debug Configurations, click ‘+’ > ‘Applications’
   * Name: ‘iOS-driver-server’
   * Main class: Click ‘…’, in ‘Choose main class’, click ‘IOSServer’
   * Use class path of module: in the dropdown, click ‘iso-server'

### Example: Using Safari go to a website and get its title ###

**In IntelliJ:**

* File > New Project
* Select Maven on the left hand side & Under Project SDK: ‘1.7 (java version)’ or ‘1.8 (java version)’
* Create anything for GroupId and ArtifactId (Ex: GroupId: 'me.<insert your name here>', artifactId: ‘testing’)

**Once project is created, write your test:**


Under pom.xml, insert selenium and junit dependencies (IntelliJ/Maven should automatically download the dependencies if necessary) 

    <dependencies>
      <dependency>
        <groupId>org.seleniumhq.selenium</groupId>
        <artifactId>selenium-server</artifactId>
        <version>2.44.0</version>
      </dependency>
      <dependency>
        <groupId>junit</groupId>
        <artifactId>junit</artifactId>
        <version>4.11</version>
        <scope>test</scope>
    </dependency>
</dependencies> 

In the project under src/test/java, create a new class called SampleTest.java

To do in IntelliJ, right click the java folder (src/test/java), select “New” > “Java Class” and label it “SampleTest”

	import org.junit.Test;
	import org.openqa.selenium.WebDriver;
	import org.openqa.selenium.remote.DesiredCapabilities;
	import org.openqa.selenium.remote.RemoteWebDriver;
	 
	import java.net.URL;
	 
	public class SampleTest {
	 
		@Test
		public void simpleSampleSeleniumTest() throws Exception {
		
			WebDriver iosDriver;
			DesiredCapabilities caps_ios = DesiredCapabilities.iphone();
			caps_ios.setCapability("simulator", true);
	 
			// try 0.0.0.0 instead of localhost if not working initially
			// remember to change the port number to match the port of the ios-server (in this example the port we are using is 5555)
			iosDriver = new RemoteWebDriver(new URL("http://localhost:5555/wd/hub"), caps_ios);
			 
			// feel free to choose another website
			iosDriver.get("http://utexas.edu");
			 
			/**
			Expected console output:
			/Library/Java/JavaVirtualMachines/jdk1.7.0_51.jdk/Contents/Home/bin/java
			ios driver's title: Home | The University of Texas at Austin
			 
			Process finished with exit code 0
			*/
			System.out.println("ios driver's title: " + iosDriver.getTitle());
			 
			iosDriver.quit();
	 
		}
	} 

#### Start the server (2 ways) ####

   *In Terminal:*

   `java -jar <path_to_jar_here_from_source> -port 5555`

   (port is optional, will default to 5555)

   *In intellij:*

  Choose ‘iOS-driver-server’ and click run or debug.

#### Once the server is started: ####
 * run the SampleTest
 * output of the console should be:
 `ios driver's title: Home | The University of Texas at Austin`