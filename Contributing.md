#### Which IDE to use
Since this project uses Gradle and the standard java project folder structure, this project is incompatible with BlueJ. It is recommended to use something like VSCode and install all suggested extensions. 

####  Running the project

This project uses Gradle to manage it's dependencies (mainly libgdx (see ....EIntrag)). In order to run this project you need to run the gradle builder which is already packaged with the project. Open a command-terminal navigate to the folder to which you cloned the repository and execute `gradlew lwjgl3:run`
If you get `Please set the JAVA_HOME variable in your environment to match the
location of your Java installation.` and have BlueJ installed, run `set JAVA_HOME="C:\Program Files\BlueJ\jdk` and try again. This needs to be done every time you open up a new terminal.

#### Deploying the project

In order to distribute the project you need to create a runnable jar file. To do this, open up a command-terminal navigate to the project folder and run `gradlew lwjgl3:dist`
The generated JAR file will be located in the lwjgl3/build/libs/ folder. It contains all necessary code as well as all your art assets from the android/assets folder and can be run either by double clicking or on the command line via java -jar jar-file-name.jar

#### Running javadoc

This project uses javadoc to generate documentation. In order to generate the javadoc files run `gradlew javadoc` in your terminal of choice. The resulting html files will be under core\build\docs. 