IntelliJ has Maven built in already so it was easy for me to wrap my hands around it.

<img width="1512" height="982" alt="Screenshot 2026-03-24 at 7 30 48 PM" src="https://github.com/user-attachments/assets/41cf8f58-6066-4995-b5a0-3b08b208a741" />

It has sections of i. plugins ii.dependencies ii. properties

PART 2: Number 2a: 
<img width="1512" height="982" alt="Screenshot 2026-03-24 at 7 57 32 PM" src="https://github.com/user-attachments/assets/db2f58b0-7db0-4626-b51a-5c8253c8d0c2" />
<img width="1512" height="982" alt="Screenshot 2026-03-24 at 7 57 32 PM" src="https://github.com/user-attachments/assets/db2f58b0-7db0-4626-b51a-5c8253c8d0c2" />

PART 2: Number 3
a. My build was successful
b. The compiled code (.class files) are located in the target/classes directory
C. There is 1 compiled source class in target/classes and 1 compiled test class in target/test-classes. This is what I expected based on the project structure.
d. /bin/sh /Applications/IntelliJ IDEA.app/Contents/plugins/maven/lib/maven3/bin/mvn -Didea.version=2025.3.1.1 -Dmaven.ext.class.path=/Applications/IntelliJ IDEA.app/Contents/plugins/maven/lib/maven-event-listener.jar -Djansi.passthrough=true -Dstyle.color=always -Dmaven.repo.local=/Users/chikodilichukwu/.m2/repository compile -f pom.xml
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF-8
WARNING: A terminally deprecated method in sun.misc.Unsafe has been called
WARNING: sun.misc.Unsafe::staticFieldBase has been called by com.google.inject.internal.aop.HiddenClassDefiner (file:/Applications/IntelliJ%20IDEA.app/Contents/plugins/maven/lib/maven3/lib/guice-5.1.0-classes.jar)
WARNING: Please consider reporting this to the maintainers of class com.google.inject.internal.aop.HiddenClassDefiner
WARNING: sun.misc.Unsafe::staticFieldBase will be removed in a future release
[INFO] Scanning for projects...
[INFO] 
[INFO] ------------------------< edu.studio:maven-lab >------------------------
[INFO] Building maven-lab 0.0.1-SNAPSHOT
[INFO]   from pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ maven-lab ---
[INFO] skip non existing resourceDirectory /Users/chikodilichukwu/Documents/GitHub/maven-lab-8545-s26-Chikodili-Chukwu/src/main/resources
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ maven-lab ---
[INFO] Nothing to compile - all classes are up to date.
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  0.198 s
[INFO] Finished at: 2026-03-31T16:43:12-04:00
[INFO] ------------------------------------------------------------------------

4. After running Maven clean again, the target directory is empty because all previously generated build files and artifacts were removed.
5. a: Yes. Maven recompiled 1 source file into target/classes and 1 test source file into target/test-classes.
b) Yes. The tests passed successfully.
c): One test was run: edu.studio.sample.SampleTest.
d): The plugins shown in the console output were the Maven Resources Plugin, Maven Compiler Plugin, and Maven Surefire Plugin.

6a). The final output of the package phase is target/maven-lab-0.0.1-SNAPSHOT-jar-with-dependencies.jar.
b) The Maven Assembly Plugin was invoked to produce the final output. [ The Maven Assembly Plugin was invoked to produce the final output.INFO] --- assembly:3.8.0:single (default) @ maven-lab ---
c) The maven-lab-0.0.1-SNAPSHOT-jar-with-dependencies.jar file contains the compiled application classes, package structure, metadata such as META-INF, and all required dependency libraries. Yes, this is what I expected because the jar-with-dependencies includes everything needed to run the application.

7 b)  output : Hello Maven

In this lab, I learned how to use Maven to manage and build a Java project. I learned how to run different phases of the Maven build lifecycle, including clean, compile, test, and package. I also learned how Maven organizes compiled files and how to generate a JAR file with dependencies. Finally, I learned how to run a Java application from the command line using the packaged JAR file.

