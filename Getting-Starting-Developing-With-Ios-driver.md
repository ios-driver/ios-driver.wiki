### Tested software
- OS: MacOS X, 10.10.1 or 10.10.2
- Java: 1.7 or 1.8
- xCode: 6.1
- IntelliJ Community Edition (https://www.jetbrains.com/idea/download/)

### How to install ios-driver environment
1. Clone the ios-driver repository
Open the terminal, then run this command:

    `git clone https://github.com/ios-driver/ios-driver.git`

2. Setting up an environment (IntelliJ):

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

### Testing
#### Creating a simple WebView test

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

**Run your test:**
    Start the server:
			in command line: 
				> java -jar <path_to_jar_here_from_source> -port 5555
				port is optional, will default to 5555
			in intellij:
				to set up:
					open the ios-driver project in IntelliJ
					click ‘run’ > ‘edit configurations’
						in Run/Debug Configurations, click ‘+’ > ‘Applications’
						Name: ‘iOS-driver-server’
						Main class: Click ‘…’, in ‘Choose main class’, click ‘IOSServer’
						Use class path of module: in the dropdown, click ‘iso-server'
				once set up, click run in the top right next to ‘iOS-driver-server’
		Once the server is started:
			go to the sample test project created above
			make sure on this line that the port matches the server port
				iosDriver = new RemoteWebDriver(new URL("http://localhost:5555/wd/hub"), caps_ios);
			run the test
			output of the console should be:
				ios driver's title: Home | The University of Texas at Austin


	Special HotKeys:
		Cmd+*click* => navigates to the class clicked on
		Cmd+’n’ => search for a class in the project

Setting Up International Mountains App Test
Download the app from: https://ios-driver.github.io/ios-driver/?page=setup
There is a built version of the app built with Xcode 6.1.1, download it.
The other link is for the source code, you can download this, import the .xproj into Xcode and build it there. You may need to do this for newer versions of Xcode

Move the InternationalMountains.app file to desired directory, you will need the absolute path to the .app file when you start the stand-alone server.

Run the server from command line with the International Mountains app under testing:
 > java -jar <path-to-jar> -app <path-to-InternationalMountains.app-file> -port 5555

In IntelliJ, create a new test case (commenting out the @Test from the SimpleTest):
	IOSCapabilities caps_ios = IOSCapabilities.iphone("InternationalMountains");
WebDriver driver = new RemoteWebDriver(new URL("http://0.0.0.0:5555/wd/hub"),caps_ios);
	
	driver.quit();
If you did not comment out the entire simpleTest, you do not need to set the simulator to true. If you did comment out/get rid of the simpleTest, you need to add this line:
	caps_ios.setCapability("simulator", true);

Now you can run the test and watch the International Mountains app launch, then quit. You can now test different aspects of the International Moutains app (such as clicking on elements, fetching the text, etc.)
Example Gist: https://gist.github.com/jacob-bobb/a3b8e725063cc89efbfd

Using the Inspector
The inspector allows you to see the current state of the app on your localhost. This uses the International Mountains app as an example.

To be able to use the inspector:
run the server in command line
> java -jar <path-to-jar> -app <path-to-InternationalMountains.app> -port 5555
In IntelliJ, set a breakpoint(s) at the desired lines
Run the test, once the simulator reaches your breakpoint, the program will pause.
In your browser, go to http://localhost:5555/inspector, this will take you to the inspector. You should be able to see a screenshot of the device at the moment the program paused, and you can then view the element hierarchy of the device.
More information on the inspector: http://ios-driver.github.io/ios-driver/?page=inspector#l10n
