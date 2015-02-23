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