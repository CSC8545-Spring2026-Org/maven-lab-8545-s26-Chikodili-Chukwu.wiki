1. What do we need to do to use Checkstyle via Maven? ADD A MAVEN PLUGIN
2. In what section is CHECKSYLE configured? <build><plugins>
3. where is the configuration file location? src/main/resources/checkstyle-config-studio.xml
4. I ran mvn checkstyle:checkstyle, which generated the Checkstyle report. I also ran mvn checkstyle:check. When checkstyle.failOnViolation was set to true, the build failed because Checkstyle violations were found. When I changed it to false, the violations were still reported, but the Maven build did not fail.

5. 
Where are the results stored
For checkstyle:checkstyle, the report is usually connected to the generated reporting output. For checkstyle:check, the result files are usually in target.

6. Checkstyle found 3 violations total in AdvancedMavenSampleApp.java. Two were EmptyBlock violations, and one was an EmptyStatement violation.

7. In what section do you see this customization? The Maven site customization is in the <reporting><plugins> section of the pom.xml.

8. I ran mvn site:site and Maven successfully generated the project website in target/site/index.html. I opened the site in the browser and saw the project name, version 0.0.1-SNAPSHOT, and the generated project documentation pages. The Project Information section included pages such as Dependencies, Maven Coordinates, About, Plugin Management, Plugins, and Summary.

The Dependencies page showed the project’s compile and test dependencies. The compile dependency included unirest-java, and the test dependency included junit-jupiter. It also showed transitive dependencies, the dependency tree, license information, and dependency file details. The Maven Coordinates page showed how this project could be referenced by other build tools, including the groupId, artifactId, and version.

The Generated Reports section listed the reports created by the Maven site build. The reports shown were Checkstyle, Surefire, Source Xref, and Test Source Xref. The Checkstyle report is for coding style violations, the Surefire report is for test results, Source Xref shows an HTML cross-reference of the Java source code, and Test Source Xref shows an HTML cross-reference of the test source code.

9. MVN CLEAN 

/bin/sh /Applications/IntelliJ IDEA.app/Contents/plugins/maven/lib/maven3/bin/mvn -Didea.version=2025.3.1.1 -Dmaven.ext.class.path=/Applications/IntelliJ IDEA.app/Contents/plugins/maven/lib/maven-event-listener.jar -Djansi.passthrough=true -Dstyle.color=always -Dmaven.repo.local=/Users/chikodilichukwu/.m2/repository clean -f pom.xml
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF-8
WARNING: A terminally deprecated method in sun.misc.Unsafe has been called
WARNING: sun.misc.Unsafe::staticFieldBase has been called by com.google.inject.internal.aop.HiddenClassDefiner (file:/Applications/IntelliJ%20IDEA.app/Contents/plugins/maven/lib/maven3/lib/guice-5.1.0-classes.jar)
WARNING: Please consider reporting this to the maintainers of class com.google.inject.internal.aop.HiddenClassDefiner
WARNING: sun.misc.Unsafe::staticFieldBase will be removed in a future release
[INFO] Scanning for projects...
[INFO] Inspecting build with total of 8 modules
[INFO] Installing Central Publishing features
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Build Order:
[INFO] 
[INFO] unirest                                                            [pom]
[INFO] unirest-java-core                                                  [jar]
[INFO] unirest-modules-gson                                               [jar]
[INFO] unirest-modules-jackson                                            [jar]
[INFO] unirest-modules-jackson-legacy                                     [jar]
[INFO] unirest-modules-mocks                                              [jar]
[INFO] unirest-bdd-tests                                                  [jar]
[INFO] unirest-java-bom                                                   [pom]
[INFO] 
[INFO] -------------------< com.konghq:unirest-java-parent >-------------------
[INFO] Building unirest 4.8.2-SNAPSHOT                                    [1/8]
[INFO]   from pom.xml
[INFO] --------------------------------[ pom ]---------------------------------
[INFO] 
[INFO] --- clean:3.2.0:clean (default-clean) @ unirest-java-parent ---
[INFO] Deleting /Users/chikodilichukwu/Documents/GitHub/unirest-java/target
[INFO] 
[INFO] --------------------< com.konghq:unirest-java-core >--------------------
[INFO] Building unirest-java-core 4.8.2-SNAPSHOT                          [2/8]
[INFO]   from unirest/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- clean:3.2.0:clean (default-clean) @ unirest-java-core ---
[INFO] Deleting /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/target
[INFO] 
[INFO] ------------------< com.konghq:unirest-modules-gson >-------------------
[INFO] Building unirest-modules-gson 4.8.2-SNAPSHOT                       [3/8]
[INFO]   from unirest-modules-gson/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- clean:3.2.0:clean (default-clean) @ unirest-modules-gson ---
[INFO] Deleting /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/target
[INFO] 
[INFO] -----------------< com.konghq:unirest-modules-jackson >-----------------
[INFO] Building unirest-modules-jackson 4.8.2-SNAPSHOT                    [4/8]
[INFO]   from unirest-modules-jackson/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- clean:3.2.0:clean (default-clean) @ unirest-modules-jackson ---
[INFO] Deleting /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson/target
[INFO] 
[INFO] -------------< com.konghq:unirest-modules-jackson-legacy >--------------
[INFO] Building unirest-modules-jackson-legacy 4.8.2-SNAPSHOT             [5/8]
[INFO]   from unirest-modules-jackson-legacy/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- clean:3.2.0:clean (default-clean) @ unirest-modules-jackson-legacy ---
[INFO] Deleting /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson-legacy/target
[INFO] 
[INFO] ------------------< com.konghq:unirest-modules-mocks >------------------
[INFO] Building unirest-modules-mocks 4.8.2-SNAPSHOT                      [6/8]
[INFO]   from unirest-modules-mocks/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- clean:3.2.0:clean (default-clean) @ unirest-modules-mocks ---
[INFO] Deleting /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/target
[INFO] 
[INFO] --------------------< com.konghq:unirest-bdd-tests >--------------------
[INFO] Building unirest-bdd-tests 4.8.2-SNAPSHOT                          [7/8]
[INFO]   from unirest-bdd-tests/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- clean:3.2.0:clean (default-clean) @ unirest-bdd-tests ---
[INFO] Deleting /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/target
[INFO] 
[INFO] --------------------< com.konghq:unirest-java-bom >---------------------
[INFO] Building unirest-java-bom 4.8.2-SNAPSHOT                           [8/8]
[INFO]   from unirest-java-bom/pom.xml
[INFO] --------------------------------[ pom ]---------------------------------
[INFO] 
[INFO] --- clean:3.2.0:clean (default-clean) @ unirest-java-bom ---
[INFO] Deleting /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-java-bom/target
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Summary for unirest 4.8.2-SNAPSHOT:
[INFO] 
[INFO] unirest ............................................ SUCCESS [  0.058 s]
[INFO] unirest-java-core .................................. SUCCESS [  0.028 s]
[INFO] unirest-modules-gson ............................... SUCCESS [  0.014 s]
[INFO] unirest-modules-jackson ............................ SUCCESS [  0.012 s]
[INFO] unirest-modules-jackson-legacy ..................... SUCCESS [  0.010 s]
[INFO] unirest-modules-mocks .............................. SUCCESS [  0.015 s]
[INFO] unirest-bdd-tests .................................. SUCCESS [  0.018 s]
[INFO] unirest-java-bom ................................... SUCCESS [  0.002 s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  0.280 s
[INFO] Finished at: 2026-04-30T17:07:27-04:00
[INFO] ------------------------------------------------------------------------

10. MVN COMPILE 
/bin/sh /Applications/IntelliJ IDEA.app/Contents/plugins/maven/lib/maven3/bin/mvn -Didea.version=2025.3.1.1 -Dmaven.ext.class.path=/Applications/IntelliJ IDEA.app/Contents/plugins/maven/lib/maven-event-listener.jar -Djansi.passthrough=true -Dstyle.color=always -Dmaven.repo.local=/Users/chikodilichukwu/.m2/repository compile -f pom.xml
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF-8
WARNING: A terminally deprecated method in sun.misc.Unsafe has been called
WARNING: sun.misc.Unsafe::staticFieldBase has been called by com.google.inject.internal.aop.HiddenClassDefiner (file:/Applications/IntelliJ%20IDEA.app/Contents/plugins/maven/lib/maven3/lib/guice-5.1.0-classes.jar)
WARNING: Please consider reporting this to the maintainers of class com.google.inject.internal.aop.HiddenClassDefiner
WARNING: sun.misc.Unsafe::staticFieldBase will be removed in a future release
[INFO] Scanning for projects...
[INFO] Inspecting build with total of 8 modules
[INFO] Installing Central Publishing features
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Build Order:
[INFO] 
[INFO] unirest                                                            [pom]
[INFO] unirest-java-core                                                  [jar]
[INFO] unirest-modules-gson                                               [jar]
[INFO] unirest-modules-jackson                                            [jar]
[INFO] unirest-modules-jackson-legacy                                     [jar]
[INFO] unirest-modules-mocks                                              [jar]
[INFO] unirest-bdd-tests                                                  [jar]
[INFO] unirest-java-bom                                                   [pom]
[INFO] 
[INFO] -------------------< com.konghq:unirest-java-parent >-------------------
[INFO] Building unirest 4.8.2-SNAPSHOT                                    [1/8]
[INFO]   from pom.xml
[INFO] --------------------------------[ pom ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-java-parent ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-java-parent ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/target/jacoco.exec
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-java-parent ---
[INFO] Skipping org.apache.maven.plugins:maven-checkstyle-plugin:3.6.0:checkstyle report goal
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-java-parent ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] --------------------< com.konghq:unirest-java-core >--------------------
[INFO] Building unirest-java-core 4.8.2-SNAPSHOT                          [2/8]
[INFO]   from unirest/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-java-core ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-java-core ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/target/jacoco.exec
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ unirest-java-core ---
[INFO] skip non existing resourceDirectory /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/resources
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ unirest-java-core ---
[INFO] Recompiling the module because of changed source code.
[INFO] Compiling 118 source files with javac [forked debug target 11] to target/classes
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-java-core ---
[INFO] Rendering content with org.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-java-core ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] ------------------< com.konghq:unirest-modules-gson >-------------------
[INFO] Building unirest-modules-gson 4.8.2-SNAPSHOT                       [3/8]
[INFO]   from unirest-modules-gson/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-gson ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-gson ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/target/jacoco.exec
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ unirest-modules-gson ---
[INFO] Copying 1 resource from src/main/resources to target/classes
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ unirest-modules-gson ---
[INFO] Recompiling the module because of changed dependency.
[INFO] Compiling 7 source files with javac [forked debug target 11] to target/classes
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-modules-gson ---
[INFO] Rendering content with org.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-modules-gson ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] -----------------< com.konghq:unirest-modules-jackson >-----------------
[INFO] Building unirest-modules-jackson 4.8.2-SNAPSHOT                    [4/8]
[INFO]   from unirest-modules-jackson/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-jackson ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-jackson ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson/target/jacoco.exec
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ unirest-modules-jackson ---
[INFO] Copying 1 resource from src/main/resources to target/classes
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ unirest-modules-jackson ---
[INFO] Recompiling the module because of changed dependency.
[INFO] Compiling 6 source files with javac [forked debug target 11] to target/classes
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-modules-jackson ---
[INFO] Rendering content with org.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-modules-jackson ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] -------------< com.konghq:unirest-modules-jackson-legacy >--------------
[INFO] Building unirest-modules-jackson-legacy 4.8.2-SNAPSHOT             [5/8]
[INFO]   from unirest-modules-jackson-legacy/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-jackson-legacy ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-jackson-legacy ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson-legacy/target/jacoco.exec
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ unirest-modules-jackson-legacy ---
[INFO] Copying 1 resource from src/main/resources to target/classes
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ unirest-modules-jackson-legacy ---
[INFO] Recompiling the module because of changed dependency.
[INFO] Compiling 6 source files with javac [forked debug target 11] to target/classes
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-modules-jackson-legacy ---
[INFO] Rendering content with org.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-modules-jackson-legacy ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] ------------------< com.konghq:unirest-modules-mocks >------------------
[INFO] Building unirest-modules-mocks 4.8.2-SNAPSHOT                      [6/8]
[INFO]   from unirest-modules-mocks/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-mocks ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-mocks ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/target/jacoco.exec
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ unirest-modules-mocks ---
[INFO] skip non existing resourceDirectory /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/resources
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ unirest-modules-mocks ---
[INFO] Recompiling the module because of changed dependency.
[INFO] Compiling 21 source files with javac [forked debug target 11] to target/classes
[WARNING] location of system modules is not set in conjunction with -source 11
  not setting the location of system modules may lead to class files that cannot run on JDK 11
    --release 11 is recommended instead of -source 11 -target 11 because it sets the location of system modules automatically
/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/FieldMatcher.java:[44,38] non-varargs call of varargs method with inexact argument type for last parameter;
  cast to Object for a varargs call
  cast to Object[] for a non-varargs call and to suppress this warning
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-modules-mocks ---
[INFO] Rendering content with org.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-modules-mocks ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] --------------------< com.konghq:unirest-bdd-tests >--------------------
[INFO] Building unirest-bdd-tests 4.8.2-SNAPSHOT                          [7/8]
[INFO]   from unirest-bdd-tests/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-bdd-tests ---
[INFO] Updating license headers...
[WARNING] Unknown file extension: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/src/test/resources/spidey.pdf
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-bdd-tests ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/target/jacoco.exec
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ unirest-bdd-tests ---
[INFO] skip non existing resourceDirectory /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/src/main/resources
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ unirest-bdd-tests ---
[INFO] No sources to compile
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-bdd-tests ---
[INFO] Rendering content with org.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-bdd-tests ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] --------------------< com.konghq:unirest-java-bom >---------------------
[INFO] Building unirest-java-bom 4.8.2-SNAPSHOT                           [8/8]
[INFO]   from unirest-java-bom/pom.xml
[INFO] --------------------------------[ pom ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-java-bom ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-java-bom ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-java-bom/target/jacoco.exec
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-java-bom ---
[INFO] Skipping org.apache.maven.plugins:maven-checkstyle-plugin:3.6.0:checkstyle report goal
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-java-bom ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Summary for unirest 4.8.2-SNAPSHOT:
[INFO] 
[INFO] unirest ............................................ SUCCESS [  0.581 s]
[INFO] unirest-java-core .................................. SUCCESS [  1.573 s]
[INFO] unirest-modules-gson ............................... SUCCESS [  0.395 s]
[INFO] unirest-modules-jackson ............................ SUCCESS [  0.381 s]
[INFO] unirest-modules-jackson-legacy ..................... SUCCESS [  0.378 s]
[INFO] unirest-modules-mocks .............................. SUCCESS [  0.432 s]
[INFO] unirest-bdd-tests .................................. SUCCESS [  0.064 s]
[INFO] unirest-java-bom ................................... SUCCESS [  0.009 s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  3.946 s
[INFO] Finished at: 2026-04-30T17:08:11-04:00
[INFO] ------------------------------------------------------------------------


11. MVN PACKAGE

/bin/sh /Applications/IntelliJ IDEA.app/Contents/plugins/maven/lib/maven3/bin/mvn -Didea.version=2025.3.1.1 -Dmaven.ext.class.path=/Applications/IntelliJ IDEA.app/Contents/plugins/maven/lib/maven-event-listener.jar -Djansi.passthrough=true -Dstyle.color=always -Dmaven.repo.local=/Users/chikodilichukwu/.m2/repository package -f pom.xml
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF-8
WARNING: A terminally deprecated method in sun.misc.Unsafe has been called
WARNING: sun.misc.Unsafe::staticFieldBase has been called by com.google.inject.internal.aop.HiddenClassDefiner (file:/Applications/IntelliJ%20IDEA.app/Contents/plugins/maven/lib/maven3/lib/guice-5.1.0-classes.jar)
WARNING: Please consider reporting this to the maintainers of class com.google.inject.internal.aop.HiddenClassDefiner
WARNING: sun.misc.Unsafe::staticFieldBase will be removed in a future release
[INFO] Scanning for projects...
[INFO] Inspecting build with total of 8 modules
[INFO] Installing Central Publishing features
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Build Order:
[INFO] 
[INFO] unirest                                                            [pom]
[INFO] unirest-java-core                                                  [jar]
[INFO] unirest-modules-gson                                               [jar]
[INFO] unirest-modules-jackson                                            [jar]
[INFO] unirest-modules-jackson-legacy                                     [jar]
[INFO] unirest-modules-mocks                                              [jar]
[INFO] unirest-bdd-tests                                                  [jar]
[INFO] unirest-java-bom                                                   [pom]
[INFO] 
[INFO] -------------------< com.konghq:unirest-java-parent >-------------------
[INFO] Building unirest 4.8.2-SNAPSHOT                                    [1/8]
[INFO]   from pom.xml
[INFO] --------------------------------[ pom ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-java-parent ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-java-parent ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/target/jacoco.exec
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-java-parent ---
[INFO] Skipping org.apache.maven.plugins:maven-checkstyle-plugin:3.6.0:checkstyle report goal
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-java-parent ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] >>> source:3.3.1:jar (attach-sources) > generate-sources @ unirest-java-parent >>>
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-java-parent ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-java-parent ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/target/jacoco.exec
[INFO] 
[INFO] <<< source:3.3.1:jar (attach-sources) < generate-sources @ unirest-java-parent <<<
[INFO] 
[INFO] 
[INFO] --- source:3.3.1:jar (attach-sources) @ unirest-java-parent ---
[INFO] 
[INFO] --- javadoc:3.8.0:jar (attach-javadocs) @ unirest-java-parent ---
[INFO] Not executing Javadoc as the project is not a Java classpath-capable package
[INFO] 
[INFO] --------------------< com.konghq:unirest-java-core >--------------------
[INFO] Building unirest-java-core 4.8.2-SNAPSHOT                          [2/8]
[INFO]   from unirest/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-java-core ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-java-core ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/target/jacoco.exec
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ unirest-java-core ---
[INFO] skip non existing resourceDirectory /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/resources
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ unirest-java-core ---
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-java-core ---
[INFO] Rendering content with org.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-java-core ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ unirest-java-core ---
[INFO] Copying 2 resources from src/test/resources to target/test-classes
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ unirest-java-core ---
[INFO] Recompiling the module because of changed source code.
[INFO] Compiling 30 source files with javac [forked debug target 11] to target/test-classes
[INFO] 
[INFO] --- surefire:3.5.4:test (default-test) @ unirest-java-core ---
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF-8
[INFO] Running kong.unirest.core.UtilTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.042 s -- in kong.unirest.core.UtilTest
[INFO] Running kong.unirest.core.UriFormatterTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in kong.unirest.core.UriFormatterTest
[INFO] Running kong.unirest.core.HeadersTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in kong.unirest.core.HeadersTest
[INFO] Running kong.unirest.core.BodyTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.unirest.core.BodyTest
[INFO] Running kong.unirest.core.CompoundInterceptorTest
Mockito is currently self-attaching to enable the inline-mock-maker. This will no longer work in future releases of the JDK. Please add Mockito as an agent to your build as described in Mockito's documentation: https://javadoc.io/doc/org.mockito/mockito-core/latest/org.mockito/org/mockito/Mockito.html#0.3
OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended
WARNING: A Java agent has been loaded dynamically (/Users/chikodilichukwu/.m2/repository/net/bytebuddy/byte-buddy-agent/1.17.7/byte-buddy-agent-1.17.7.jar)
WARNING: If a serviceability tool is in use, please run with -XX:+EnableDynamicAgentLoading to hide this warning
WARNING: If a serviceability tool is not in use, please run with -Djdk.instrument.traceUsage for more information
WARNING: Dynamic loading of agents will be disallowed by default in a future release
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.419 s -- in kong.unirest.core.CompoundInterceptorTest
[INFO] Running kong.unirest.core.RequestFactoryTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.031 s -- in kong.unirest.core.RequestFactoryTest
[INFO] Running kong.unirest.core.InputStreamPartTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.unirest.core.InputStreamPartTest
[INFO] Running kong.unirest.core.UniByteArrayBodyTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.unirest.core.UniByteArrayBodyTest
[INFO] Running kong.unirest.core.PagedListTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.016 s -- in kong.unirest.core.PagedListTest
[INFO] Running kong.unirest.core.java.SseResponseHandlerTest
[INFO] Tests run: 11, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.019 s -- in kong.unirest.core.java.SseResponseHandlerTest
[INFO] Running kong.unirest.core.ConfigTest
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.085 s -- in kong.unirest.core.ConfigTest
[INFO] Running kong.unirest.core.BaseRequestTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in kong.unirest.core.BaseRequestTest
[INFO] Running kong.unirest.core.ResponseUtilsTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in kong.unirest.core.ResponseUtilsTest
[INFO] Running kong.unirest.core.UnirestInstanceTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in kong.unirest.core.UnirestInstanceTest
[INFO] Running kong.unirest.core.ParamPartTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.unirest.core.ParamPartTest
[INFO] Running kong.unirest.core.json.CoreFactoryTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in kong.unirest.core.json.CoreFactoryTest
[INFO] Running kong.unirest.core.ByteArrayPartTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.unirest.core.ByteArrayPartTest
[INFO] Running kong.unirest.core.CacheManagerTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in kong.unirest.core.CacheManagerTest
[INFO] Running kong.unirest.core.FilePartTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.unirest.core.FilePartTest
[INFO] Running kong.unirest.core.MonitorWrapperTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in kong.unirest.core.MonitorWrapperTest
[INFO] Running kong.unirest.core.PathTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in kong.unirest.core.PathTest
[INFO] Running kong.unirest.core.HeaderEntryTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.unirest.core.HeaderEntryTest
[INFO] Running kong.unirest.core.HttpMethodTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.unirest.core.HttpMethodTest
[INFO] Running kong.unirest.core.UnibodyStringTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in kong.unirest.core.UnibodyStringTest
[INFO] Running kong.unirest.core.RetryStrategyTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in kong.unirest.core.RetryStrategyTest
[INFO] Running kong.unirest.core.ContentTypeTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.unirest.core.ContentTypeTest
[INFO] Running kong.unirest.core.ClientFactoryTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.unirest.core.ClientFactoryTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 125, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] --- jar:3.1.0:jar (default-jar) @ unirest-java-core ---
[INFO] Building jar: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/target/unirest-java-core-4.8.2-SNAPSHOT.jar
[INFO] 
[INFO] >>> source:3.3.1:jar (attach-sources) > generate-sources @ unirest-java-core >>>
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-java-core ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-java-core ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/target/jacoco.exec
[INFO] 
[INFO] <<< source:3.3.1:jar (attach-sources) < generate-sources @ unirest-java-core <<<
[INFO] 
[INFO] 
[INFO] --- source:3.3.1:jar (attach-sources) @ unirest-java-core ---
[INFO] Building jar: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/target/unirest-java-core-4.8.2-SNAPSHOT-sources.jar
[INFO] 
[INFO] --- javadoc:3.8.0:jar (attach-javadocs) @ unirest-java-core ---
[INFO] No previous run data found, generating javadoc.
[WARNING] Javadoc Warnings
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/HttpResponse.java:33: warning: no main description
[WARNING] * @param <T> a Http Response holding a specific type of body.
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/FailedResponse.java:37: warning: no @param for <T>
[WARNING] public class FailedResponse<T> implements HttpResponse<T> {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/HttpRequest.java:44: warning: no @param for <R>
[WARNING] public interface HttpRequest<R extends HttpRequest>  {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/HttpResponse.java:38: warning: no main description
[WARNING] * @return the HTTP status code.
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/HttpResponse.java:43: warning: no main description
[WARNING] * @return status text
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/HttpResponse.java:48: warning: no main description
[WARNING] * @return Response Headers (map) with <b>same case</b> as server response.
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/HttpResponse.java:54: warning: no main description
[WARNING] * @return the body
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/HttpResponse.java:108: warning: no main description
[WARNING] * @return true if the response was a 200-series response and no mapping exception happened, else false
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/HttpResponse.java:128: warning: no main description
[WARNING] * @return a Summary of the HttpRequest that created this response
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/BasicResponse.java:28: warning: no comment
[WARNING] public class BasicResponse<T> extends BaseResponse<T> {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/BasicResponse.java:41: warning: no comment
[WARNING] public BasicResponse(RawResponse httpResponse) {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/BasicResponse.java:46: warning: no comment
[WARNING] public BasicResponse(RawResponse httpResponse, String ogBody, RuntimeException ex) {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/BasicResponse.java:36: warning: no comment
[WARNING] public BasicResponse(RawResponse httpResponse, T body) {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/BaseResponse.java:181: warning: no comment
[WARNING] protected abstract String getRawBody();
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/BaseResponse.java:96: warning: no comment
[WARNING] protected void setParsingException(String originalBody, RuntimeException e) {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Body.java:34: warning: no comment
[WARNING] public interface Body {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Body.java:59: warning: no comment
[WARNING] default String getBoundary() {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Body.java:39: warning: no comment
[WARNING] default Charset getCharset(){
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Body.java:63: warning: no comment
[WARNING] default BodyPart getField(String name){
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Body.java:51: warning: no comment
[WARNING] default MultipartMode getMode(){
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Body.java:55: warning: no comment
[WARNING] default ProgressMonitor getMonitor(){
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Body.java:37: warning: no comment
[WARNING] boolean isEntityBody();
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Body.java:35: warning: no comment
[WARNING] boolean isMultiPart();
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Body.java:43: warning: no comment
[WARNING] default Collection<BodyPart> multiParts(){
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Body.java:47: warning: no comment
[WARNING] default BodyPart uniPart(){
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/BodyPart.java:30: warning: no comment
[WARNING] public abstract class BodyPart<T> implements Comparable { ;
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/BodyPart.java:36: warning: no comment
[WARNING] protected BodyPart(T value, String name, String contentType) {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/BodyPart.java:51: warning: no comment
[WARNING] public String getContentType() {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/BodyPart.java:65: warning: no comment
[WARNING] public String getFileName(){
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/BodyPart.java:61: warning: no comment
[WARNING] public String getName() {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/BodyPart.java:47: warning: no comment
[WARNING] public Class<?> getPartType(){
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/BodyPart.java:43: warning: no comment
[WARNING] public T getValue() {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/BodyPart.java:78: warning: no comment
[WARNING] abstract public boolean isFile();
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ByteArrayPart.java:29: warning: no comment
[WARNING] public class ByteArrayPart extends BodyPart<byte[]> {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ByteResponse.java:33: warning: no comment
[WARNING] public class ByteResponse extends BaseResponse<byte[]> {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ByteResponse.java:36: warning: no comment
[WARNING] public ByteResponse(RawResponse r, ProgressMonitor downloadMonitor) {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ByteResponse.java:50: warning: no comment
[WARNING] public static byte[] getBytes(InputStream is) throws IOException {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ByteResponse.java:74: warning: no comment
[WARNING] public static boolean isGzipped(String value) {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Cache.java:66: warning: no comment
[WARNING] class Builder {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Cache.java:66: warning: use of default constructor, which does not provide a comment
[WARNING] class Builder {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Callback.java:28: warning: no comment
[WARNING] public interface Callback<T> {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Callback.java:33: warning: no comment
[WARNING] default void cancelled(){}
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Callback.java:29: warning: no comment
[WARNING] void completed(HttpResponse<T> response);
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Callback.java:31: warning: no comment
[WARNING] default void failed(UnirestException e){}
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Client.java:40: warning: no main description
[WARNING] * @param <T> the underlying client
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Client.java:87: warning: no comment
[WARNING] Stream<Event> sse(SseRequest request);
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:733: warning: no main description
[WARNING] * @return if cookie management should be enabled.
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:741: warning: no main description
[WARNING] * @return if the clients should follow redirects
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:749: warning: no main description
[WARNING] * @return the connection timeout in milliseconds
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:757: warning: no main description
[WARNING] * @return the connection timeout in milliseconds
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:765: warning: no main description
[WARNING] * @return a security keystore if one has been provided
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:772: warning: no main description
[WARNING] * @return The password for the keystore if provided
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:779: warning: no main description
[WARNING] * @return a configured object mapper
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:800: warning: no main description
[WARNING] * @return the configured proxy configuration
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:807: warning: no main description
[WARNING] * @return if the system will pick up system properties (default is false)
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:814: warning: no main description
[WARNING] * @return the default encoding (UTF-8 is the default default)
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:821: warning: no main description
[WARNING] * @return if request compression is on (default is true)
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:838: warning: no main description
[WARNING] * @return the configured Cookie Spec
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:845: warning: no main description
[WARNING] * @return the currently configured UniMetric object
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:852: warning: no main description
[WARNING] * @return the currently configured Interceptor
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:859: warning: no main description
[WARNING] * @return the SSL connection configuration
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:866: warning: no main description
[WARNING] * @return the ciphers for the SSL connection configuration
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:873: warning: no main description
[WARNING] * @return the protocols for the SSL connection configuration
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:880: warning: no main description
[WARNING] * @return the default base URL
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:887: warning: no main description
[WARNING] * @return the custom executor
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:894: warning: no main description
[WARNING] * @return the preferred http version
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:900: warning: no main description
[WARNING] * @return if unirest will retry requests on 429/529
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:907: warning: no main description
[WARNING] * @return the max number of times to attempt to do a 429/529 retry-after
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:914: warning: no main description
[WARNING] * @return the maximum life span of persistent connections regardless of their expiration setting.
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:925: warning: no main description
[WARNING] * @return the RetryStrategy configured
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:947: warning: no description for @param
[WARNING] * @param auth
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:956: warning: no main description
[WARNING] * @return the authenticator registered with the config
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:963: warning: no main description
[WARNING] * @return the ProxySelector
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:47: warning: no comment
[WARNING] public class Config {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:48: warning: no comment
[WARNING] public static final int DEFAULT_CONNECT_TIMEOUT = 10000;
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:50: warning: no comment
[WARNING] public static final String JDK_HTTPCLIENT_DISABLE_HOST_NAME_VERIFICATION = "jdk.internal.httpclient.disableHostnameVerification";
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:49: warning: no comment
[WARNING] public static final String JDK_HTTPCLIENT_KEEPALIVE_TIMEOUT = "jdk.httpclient.keepalive.timeout";
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/Config.java:82: warning: no comment
[WARNING] public Config() {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ContentType.java:35: warning: no comment
[WARNING] public class ContentType {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ContentType.java:38: warning: no comment
[WARNING] public static final ContentType APPLICATION_ATOM_XML = create("application/atom+xml", ISO_8859_1);
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ContentType.java:39: warning: no comment
[WARNING] public static final ContentType APPLICATION_FORM_URLENCODED = create("application/x-www-form-urlencoded", ISO_8859_1);
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ContentType.java:40: warning: no comment
[WARNING] public static final ContentType APPLICATION_JSON = create("application/json", StandardCharsets.UTF_8);
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ContentType.java:41: warning: no comment
[WARNING] public static final ContentType APPLICATION_JSON_PATCH = create("application/json-patch+json");
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ContentType.java:42: warning: no comment
[WARNING] public static final ContentType APPLICATION_OCTET_STREAM = create("application/octet-stream", true);
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ContentType.java:47: warning: no comment
[WARNING] public static final ContentType APPLICATION_PDF = create("application/pdf", true);
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ContentType.java:44: warning: no comment
[WARNING] public static final ContentType APPLICATION_SVG_XML = create("application/svg+xml", ISO_8859_1);
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ContentType.java:45: warning: no comment
[WARNING] public static final ContentType APPLICATION_XHTML_XML = create("application/xhtml+xml", ISO_8859_1);
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ContentType.java:46: warning: no comment
[WARNING] public static final ContentType APPLICATION_XML = create("application/xml", ISO_8859_1);
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ContentType.java:43: warning: no comment
[WARNING] public static final ContentType BINARY_OCTET_STREAM = create("binary/octet-stream", true);
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ContentType.java:59: warning: no comment
[WARNING] public static final ContentType EVENT_STREAMS = create("text/event-stream", StandardCharsets.UTF_8);
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ContentType.java:48: warning: no comment
[WARNING] public static final ContentType IMAGE_BMP = create("image/bmp", true);
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ContentType.java:49: warning: no comment
[WARNING] public static final ContentType IMAGE_GIF = create("image/gif", true);
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ContentType.java:50: warning: no comment
[WARNING] public static final ContentType IMAGE_JPEG = create("image/jpeg", true);
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ContentType.java:51: warning: no comment
[WARNING] public static final ContentType IMAGE_PNG = create("image/png", true);
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ContentType.java:52: warning: no comment
[WARNING] public static final ContentType IMAGE_SVG = create("image/svg+xml");
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ContentType.java:53: warning: no comment
[WARNING] public static final ContentType IMAGE_TIFF = create("image/tiff", true);
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ContentType.java:54: warning: no comment
[WARNING] public static final ContentType IMAGE_WEBP = create("image/webp", true);
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ContentType.java:55: warning: no comment
[WARNING] public static final ContentType MULTIPART_FORM_DATA = create("multipart/form-data", ISO_8859_1);
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ContentType.java:56: warning: no comment
[WARNING] public static final ContentType TEXT_HTML = create("text/html", ISO_8859_1);
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/java/kong/unirest/core/ContentType.java:57: warning: no comment
[WARNING] public static final ContentType TEXT_PLAIN = create("text/plain", ISO_8859_1);
[WARNING] ^
[WARNING] 100 warnings
[INFO] Building jar: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/target/unirest-java-core-4.8.2-SNAPSHOT-javadoc.jar
[INFO] 
[INFO] ------------------< com.konghq:unirest-modules-gson >-------------------
[INFO] Building unirest-modules-gson 4.8.2-SNAPSHOT                       [3/8]
[INFO]   from unirest-modules-gson/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-gson ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-gson ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/target/jacoco.exec
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ unirest-modules-gson ---
[INFO] Copying 1 resource from src/main/resources to target/classes
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ unirest-modules-gson ---
[INFO] Recompiling the module because of changed dependency.
[INFO] Compiling 7 source files with javac [forked debug target 11] to target/classes
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-modules-gson ---
[INFO] Rendering content with org.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-modules-gson ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ unirest-modules-gson ---
[INFO] Copying 1 resource from src/test/resources to target/test-classes
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ unirest-modules-gson ---
[INFO] Recompiling the module because of changed dependency.
[INFO] Compiling 6 source files with javac [forked debug target 11] to target/test-classes
[INFO] 
[INFO] --- surefire:3.5.4:test (default-test) @ unirest-modules-gson ---
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF-8
[INFO] Running kong.unirest.modules.gson.JsonObjectMapperTest
[INFO] Tests run: 27, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.065 s -- in kong.unirest.modules.gson.JsonObjectMapperTest
[INFO] Running kong.unirest.modules.gson.JSONPointerTest
[INFO] Tests run: 23, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.017 s -- in kong.unirest.modules.gson.JSONPointerTest
[INFO] Running kong.unirest.modules.gson.GsonCoreFactoryTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in kong.unirest.modules.gson.GsonCoreFactoryTest
[INFO] Running kong.unirest.modules.gson.JSONObjectTest
[INFO] Tests run: 55, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.042 s -- in kong.unirest.modules.gson.JSONObjectTest
[INFO] Running kong.unirest.modules.gson.JSONArrayTest
[INFO] Tests run: 38, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in kong.unirest.modules.gson.JSONArrayTest
[INFO] Running kong.unirest.modules.gson.GsonObjectMapperTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in kong.unirest.modules.gson.GsonObjectMapperTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 150, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] --- jar:3.1.0:jar (default-jar) @ unirest-modules-gson ---
[INFO] Building jar: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/target/unirest-modules-gson-4.8.2-SNAPSHOT.jar
[INFO] 
[INFO] >>> source:3.3.1:jar (attach-sources) > generate-sources @ unirest-modules-gson >>>
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-gson ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-gson ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/target/jacoco.exec
[INFO] 
[INFO] <<< source:3.3.1:jar (attach-sources) < generate-sources @ unirest-modules-gson <<<
[INFO] 
[INFO] 
[INFO] --- source:3.3.1:jar (attach-sources) @ unirest-modules-gson ---
[INFO] Building jar: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/target/unirest-modules-gson-4.8.2-SNAPSHOT-sources.jar
[INFO] 
[INFO] --- javadoc:3.8.0:jar (attach-javadocs) @ unirest-modules-gson ---
[INFO] No previous run data found, generating javadoc.
[WARNING] Javadoc Warnings
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/src/main/java/kong/unirest/modules/gson/GsonEngine.java:43: warning: no comment
[WARNING] public class GsonEngine implements JsonEngine {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/src/main/java/kong/unirest/modules/gson/GsonEngine.java:50: warning: no comment
[WARNING] public GsonEngine() {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/src/main/java/kong/unirest/modules/gson/GsonNull.java:31: warning: no comment
[WARNING] public class GsonNull extends GsonElement<JsonNull> implements JsonEngine.Primitive {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/src/main/java/kong/unirest/modules/gson/GsonElement.java:36: warning: no comment
[WARNING] protected T element;
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/src/main/java/kong/unirest/modules/gson/GsonObject.java:35: warning: no comment
[WARNING] public class GsonObject extends GsonElement<JsonObject> implements JsonEngine.Object {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/src/main/java/kong/unirest/modules/gson/GsonObject.java:40: warning: no comment
[WARNING] public GsonObject() {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/src/main/java/kong/unirest/modules/gson/GsonObjectMapper.java:64: warning: no comment
[WARNING] public class GsonObjectMapper implements ObjectMapper {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/src/main/java/kong/unirest/modules/gson/GsonObjectMapper.java:66: warning: no comment
[WARNING] public static final String ISO_8601 = "yyyy-MM-dd'T'HH:mm'Z'";
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/src/main/java/kong/unirest/modules/gson/GsonObjectMapper.java:69: warning: no comment
[WARNING] public GsonObjectMapper() {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/src/main/java/kong/unirest/modules/gson/GsonObjectMapper.java:73: warning: no comment
[WARNING] public GsonObjectMapper(Gson gson) {
[WARNING] ^
[WARNING] 10 warnings
[INFO] Building jar: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/target/unirest-modules-gson-4.8.2-SNAPSHOT-javadoc.jar
[INFO] 
[INFO] -----------------< com.konghq:unirest-modules-jackson >-----------------
[INFO] Building unirest-modules-jackson 4.8.2-SNAPSHOT                    [4/8]
[INFO]   from unirest-modules-jackson/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-jackson ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-jackson ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson/target/jacoco.exec
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ unirest-modules-jackson ---
[INFO] Copying 1 resource from src/main/resources to target/classes
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ unirest-modules-jackson ---
[INFO] Recompiling the module because of changed dependency.
[INFO] Compiling 6 source files with javac [forked debug target 11] to target/classes
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-modules-jackson ---
[INFO] Rendering content with org.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-modules-jackson ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ unirest-modules-jackson ---
[INFO] Copying 1 resource from src/test/resources to target/test-classes
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ unirest-modules-jackson ---
[INFO] Recompiling the module because of changed dependency.
[INFO] Compiling 6 source files with javac [forked debug target 11] to target/test-classes
[INFO] 
[INFO] --- surefire:3.5.4:test (default-test) @ unirest-modules-jackson ---
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF-8
[INFO] Running kong.unirest.modules.jackson.JacksonObjectMapperTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.110 s -- in kong.unirest.modules.jackson.JacksonObjectMapperTest
[INFO] Running kong.unirest.modules.jackson.JacksonTimeTests
[INFO] Tests run: 25, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.029 s -- in kong.unirest.modules.jackson.JacksonTimeTests
[INFO] Running kong.unirest.modules.jackson.JSONPointerTest
[INFO] Tests run: 23, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in kong.unirest.modules.jackson.JSONPointerTest
[INFO] Running kong.unirest.modules.jackson.JSONObjectTest
[INFO] Tests run: 55, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.032 s -- in kong.unirest.modules.jackson.JSONObjectTest
[INFO] Running kong.unirest.modules.jackson.JSONArrayTest
[INFO] Tests run: 38, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in kong.unirest.modules.jackson.JSONArrayTest
[INFO] Running kong.unirest.modules.jackson.JacksonCoreFactoryTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in kong.unirest.modules.jackson.JacksonCoreFactoryTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 148, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] --- jar:3.1.0:jar (default-jar) @ unirest-modules-jackson ---
[INFO] Building jar: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson/target/unirest-modules-jackson-4.8.2-SNAPSHOT.jar
[INFO] 
[INFO] >>> source:3.3.1:jar (attach-sources) > generate-sources @ unirest-modules-jackson >>>
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-jackson ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-jackson ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson/target/jacoco.exec
[INFO] 
[INFO] <<< source:3.3.1:jar (attach-sources) < generate-sources @ unirest-modules-jackson <<<
[INFO] 
[INFO] 
[INFO] --- source:3.3.1:jar (attach-sources) @ unirest-modules-jackson ---
[INFO] Building jar: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson/target/unirest-modules-jackson-4.8.2-SNAPSHOT-sources.jar
[INFO] 
[INFO] --- javadoc:3.8.0:jar (attach-javadocs) @ unirest-modules-jackson ---
[INFO] No previous run data found, generating javadoc.
[WARNING] Javadoc Warnings
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson/src/main/java/kong/unirest/modules/jackson/JacksonEngine.java:44: warning: no comment
[WARNING] public class JacksonEngine implements JsonEngine {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson/src/main/java/kong/unirest/modules/jackson/JacksonEngine.java:48: warning: no comment
[WARNING] public JacksonEngine(){
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson/src/main/java/kong/unirest/modules/jackson/JacksonObjectMapper.java:63: warning: no comment
[WARNING] public class JacksonObjectMapper implements ObjectMapper {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson/src/main/java/kong/unirest/modules/jackson/JacksonObjectMapper.java:66: warning: no comment
[WARNING] public JacksonObjectMapper(){
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson/src/main/java/kong/unirest/modules/jackson/JacksonObjectMapper.java:82: warning: no comment
[WARNING] public JacksonObjectMapper(tools.jackson.databind.ObjectMapper om){
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson/src/main/java/kong/unirest/modules/jackson/JacksonObjectMapper.java:86: warning: no comment
[WARNING] public tools.jackson.databind.ObjectMapper getJacksonMapper(){
[WARNING] ^
[WARNING] 6 warnings
[INFO] Building jar: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson/target/unirest-modules-jackson-4.8.2-SNAPSHOT-javadoc.jar
[INFO] 
[INFO] -------------< com.konghq:unirest-modules-jackson-legacy >--------------
[INFO] Building unirest-modules-jackson-legacy 4.8.2-SNAPSHOT             [5/8]
[INFO]   from unirest-modules-jackson-legacy/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-jackson-legacy ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-jackson-legacy ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson-legacy/target/jacoco.exec
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ unirest-modules-jackson-legacy ---
[INFO] Copying 1 resource from src/main/resources to target/classes
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ unirest-modules-jackson-legacy ---
[INFO] Recompiling the module because of changed dependency.
[INFO] Compiling 6 source files with javac [forked debug target 11] to target/classes
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-modules-jackson-legacy ---
[INFO] Rendering content with org.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-modules-jackson-legacy ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ unirest-modules-jackson-legacy ---
[INFO] Copying 1 resource from src/test/resources to target/test-classes
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ unirest-modules-jackson-legacy ---
[INFO] Recompiling the module because of changed dependency.
[INFO] Compiling 6 source files with javac [forked debug target 11] to target/test-classes
[INFO] 
[INFO] --- surefire:3.5.4:test (default-test) @ unirest-modules-jackson-legacy ---
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF-8
[INFO] Running kong.unirest.modules.jackson2.JacksonObjectMapperTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.107 s -- in kong.unirest.modules.jackson2.JacksonObjectMapperTest
[INFO] Running kong.unirest.modules.jackson2.JacksonTimeTests
[INFO] Tests run: 25, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.031 s -- in kong.unirest.modules.jackson2.JacksonTimeTests
[INFO] Running kong.unirest.modules.jackson2.JSONPointerTest
[INFO] Tests run: 23, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 s -- in kong.unirest.modules.jackson2.JSONPointerTest
[INFO] Running kong.unirest.modules.jackson2.JSONObjectTest
[INFO] Tests run: 55, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.032 s -- in kong.unirest.modules.jackson2.JSONObjectTest
[INFO] Running kong.unirest.modules.jackson2.JSONArrayTest
[INFO] Tests run: 38, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in kong.unirest.modules.jackson2.JSONArrayTest
[INFO] Running kong.unirest.modules.jackson2.JacksonCoreFactoryTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 s -- in kong.unirest.modules.jackson2.JacksonCoreFactoryTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 148, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] --- jar:3.1.0:jar (default-jar) @ unirest-modules-jackson-legacy ---
[INFO] Building jar: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson-legacy/target/unirest-modules-jackson-legacy-4.8.2-SNAPSHOT.jar
[INFO] 
[INFO] >>> source:3.3.1:jar (attach-sources) > generate-sources @ unirest-modules-jackson-legacy >>>
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-jackson-legacy ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-jackson-legacy ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson-legacy/target/jacoco.exec
[INFO] 
[INFO] <<< source:3.3.1:jar (attach-sources) < generate-sources @ unirest-modules-jackson-legacy <<<
[INFO] 
[INFO] 
[INFO] --- source:3.3.1:jar (attach-sources) @ unirest-modules-jackson-legacy ---
[INFO] Building jar: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson-legacy/target/unirest-modules-jackson-legacy-4.8.2-SNAPSHOT-sources.jar
[INFO] 
[INFO] --- javadoc:3.8.0:jar (attach-javadocs) @ unirest-modules-jackson-legacy ---
[INFO] No previous run data found, generating javadoc.
[WARNING] Javadoc Warnings
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson-legacy/src/main/java/kong/unirest/modules/jackson2/JacksonEngine.java:42: warning: no comment
[WARNING] public class JacksonEngine implements JsonEngine {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson-legacy/src/main/java/kong/unirest/modules/jackson2/JacksonEngine.java:46: warning: no comment
[WARNING] public JacksonEngine(){
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson-legacy/src/main/java/kong/unirest/modules/jackson2/JacksonObjectMapper.java:64: warning: no comment
[WARNING] public class JacksonObjectMapper implements ObjectMapper {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson-legacy/src/main/java/kong/unirest/modules/jackson2/JacksonObjectMapper.java:67: warning: no comment
[WARNING] public JacksonObjectMapper(){
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson-legacy/src/main/java/kong/unirest/modules/jackson2/JacksonObjectMapper.java:84: warning: no comment
[WARNING] public JacksonObjectMapper(com.fasterxml.jackson.databind.ObjectMapper om){
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson-legacy/src/main/java/kong/unirest/modules/jackson2/JacksonObjectMapper.java:88: warning: no comment
[WARNING] public com.fasterxml.jackson.databind.ObjectMapper getJacksonMapper(){
[WARNING] ^
[WARNING] 6 warnings
[INFO] Building jar: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson-legacy/target/unirest-modules-jackson-legacy-4.8.2-SNAPSHOT-javadoc.jar
[INFO] 
[INFO] ------------------< com.konghq:unirest-modules-mocks >------------------
[INFO] Building unirest-modules-mocks 4.8.2-SNAPSHOT                      [6/8]
[INFO]   from unirest-modules-mocks/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-mocks ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-mocks ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/target/jacoco.exec
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ unirest-modules-mocks ---
[INFO] skip non existing resourceDirectory /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/resources
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ unirest-modules-mocks ---
[INFO] Recompiling the module because of changed dependency.
[INFO] Compiling 21 source files with javac [forked debug target 11] to target/classes
[WARNING] location of system modules is not set in conjunction with -source 11
  not setting the location of system modules may lead to class files that cannot run on JDK 11
    --release 11 is recommended instead of -source 11 -target 11 because it sets the location of system modules automatically
/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/FieldMatcher.java:[44,38] non-varargs call of varargs method with inexact argument type for last parameter;
  cast to Object for a varargs call
  cast to Object[] for a non-varargs call and to suppress this warning
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-modules-mocks ---
[INFO] Rendering content with org.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-modules-mocks ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ unirest-modules-mocks ---
[INFO] skip non existing resourceDirectory /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/test/resources
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ unirest-modules-mocks ---
[INFO] Recompiling the module because of changed dependency.
[INFO] Compiling 21 source files with javac [forked debug target 11] to target/test-classes
[INFO] 
[INFO] --- surefire:3.5.4:test (default-test) @ unirest-modules-mocks ---
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF-8
[INFO] Running kong.tests.RegistrationTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.068 s -- in kong.tests.RegistrationTest
[INFO] Running kong.tests.MetricsTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in kong.tests.MetricsTest
[INFO] Running kong.tests.MockClientInterceptorIssueTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in kong.tests.MockClientInterceptorIssueTest
[INFO] Running kong.tests.AsyncTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.tests.AsyncTest
[INFO] Running kong.tests.MockWebSocketTest
Mockito is currently self-attaching to enable the inline-mock-maker. This will no longer work in future releases of the JDK. Please add Mockito as an agent to your build as described in Mockito's documentation: https://javadoc.io/doc/org.mockito/mockito-core/latest/org.mockito/org/mockito/Mockito.html#0.3
WARNING: A Java agent has been loaded dynamically (/Users/chikodilichukwu/.m2/repository/net/bytebuddy/byte-buddy-agent/1.17.7/byte-buddy-agent-1.17.7.jar)
WARNING: If a serviceability tool is in use, please run with -XX:+EnableDynamicAgentLoading to hide this warning
WARNING: If a serviceability tool is not in use, please run with -Djdk.instrument.traceUsage for more information
WARNING: Dynamic loading of agents will be disallowed by default in a future release
OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.321 s -- in kong.tests.MockWebSocketTest
[INFO] Running kong.tests.RawResponseTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in kong.tests.RawResponseTest
[INFO] Running kong.tests.VerifyTimesTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in kong.tests.VerifyTimesTest
[INFO] Running kong.tests.ResponseHandlerTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.tests.ResponseHandlerTest
[INFO] Running kong.tests.DefultResponseTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 s -- in kong.tests.DefultResponseTest
[INFO] Running kong.tests.ExpectedResponseTest
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.017 s -- in kong.tests.ExpectedResponseTest
[INFO] Running kong.tests.MultipleExpectsTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.tests.MultipleExpectsTest
[INFO] Running kong.tests.ErrorTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in kong.tests.ErrorTest
[INFO] Running kong.tests.AssertTest
[INFO] Tests run: 22, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in kong.tests.AssertTest
[INFO] Running kong.tests.BodyMatchingTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in kong.tests.BodyMatchingTest
[INFO] Running kong.tests.DocumentationExamplesTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in kong.tests.DocumentationExamplesTest
[INFO] Running kong.unirest.core.TimesTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in kong.unirest.core.TimesTest
[INFO] Running kong.unirest.core.MockWebSocketResponseTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in kong.unirest.core.MockWebSocketResponseTest
[INFO] Running kong.unirest.core.MockListenerTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in kong.unirest.core.MockListenerTest
[INFO] Running kong.unirest.core.MockResponseTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in kong.unirest.core.MockResponseTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 105, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] --- jar:3.1.0:jar (default-jar) @ unirest-modules-mocks ---
[INFO] Building jar: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/target/unirest-modules-mocks-4.8.2-SNAPSHOT.jar
[INFO] 
[INFO] >>> source:3.3.1:jar (attach-sources) > generate-sources @ unirest-modules-mocks >>>
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-mocks ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-mocks ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/target/jacoco.exec
[INFO] 
[INFO] <<< source:3.3.1:jar (attach-sources) < generate-sources @ unirest-modules-mocks <<<
[INFO] 
[INFO] 
[INFO] --- source:3.3.1:jar (attach-sources) @ unirest-modules-mocks ---
[INFO] Building jar: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/target/unirest-modules-mocks-4.8.2-SNAPSHOT-sources.jar
[INFO] 
[INFO] --- javadoc:3.8.0:jar (attach-javadocs) @ unirest-modules-mocks ---
[INFO] No previous run data found, generating javadoc.
[WARNING] Javadoc Warnings
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/SocketSet.java:34: warning: no @param for <S>
[WARNING] public class SocketSet<S extends WebSocket, L extends WebSocket.Listener> {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/SocketSet.java:34: warning: no @param for <L>
[WARNING] public class SocketSet<S extends WebSocket, L extends WebSocket.Listener> {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/EqualsBodyMatcher.java:31: warning: no comment
[WARNING] public class EqualsBodyMatcher implements BodyMatcher {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/EqualsBodyMatcher.java:34: warning: no comment
[WARNING] public EqualsBodyMatcher(String body) {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/Expectation.java:116: warning: no comment
[WARNING] Expectation times(Times never);
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/Expectation.java:114: warning: no comment
[WARNING] void verify(Times times);
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/ExpectedResponse.java:50: warning: @param "key" has already been specified
[WARNING] * @param key the header value
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/ExpectedResponse.java:53: warning: no @param for value
[WARNING] ExpectedResponse withHeader(String key, String value);
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/ExpectedResponse.java:111: warning: no comment
[WARNING] void verify(Times times);
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/Matchers.java:31: warning: use of default constructor, which does not provide a comment
[WARNING] public class Matchers {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/MatchStatus.java:46: warning: no main description
[WARNING] * @return Was it successful or not?
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/MatchStatus.java:53: warning: no main description
[WARNING] * @return a description of the failure (if any) or null
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/MockClient.java:223: warning: no @return
[WARNING] public ExpectedResponse defaultResponse() {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/MockClient.java:52: warning: no comment
[WARNING] public MockClient(Supplier<Config> config){
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/MockClient.java:150: warning: no comment
[WARNING] public SocketSet<MockWebSocket, MockListener> serversSocket() {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/MockConfig.java:31: warning: use of default constructor, which does not provide a comment
[WARNING] public class MockConfig extends Config {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/MockListener.java:38: warning: use of default constructor, which does not provide a comment
[WARNING] public class MockListener implements WebSocket.Listener {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/MockListener.java:96: warning: no comment
[WARNING] public void assertIsClosed(int status, String message) {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/MockListener.java:127: warning: no comment
[WARNING] public void assertIsOpen() {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/MockListener.java:90: warning: no comment
[WARNING] public void assertReceivedMessage(Object message, boolean last) {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/MockRawResponse.java:35: warning: no comment
[WARNING] public class MockRawResponse implements RawResponse {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/MockRawResponse.java:43: warning: no comment
[WARNING] public MockRawResponse(String responseBody, Headers responseHeaders, int status,
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/MockWebSocket.java:36: warning: use of default constructor, which does not provide a comment
[WARNING] public class MockWebSocket implements WebSocket {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/MockWebSocket.java:97: warning: no comment
[WARNING] public void init(SocketSet otherSide) {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/SocketSet.java:40: warning: no comment
[WARNING] public SocketSet(S socket, L listener, String name){
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/SocketSet.java:50: warning: no comment
[WARNING] public L getListener() {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/SocketSet.java:54: warning: no comment
[WARNING] public String getName() {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/SocketSet.java:46: warning: no comment
[WARNING] public S getSocket() {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/SocketSet.java:63: warning: no comment
[WARNING] public void open() {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/Times.java:30: warning: no comment
[WARNING] public abstract class Times {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/Times.java:107: warning: no comment
[WARNING] public static class EvaluationResult {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/Times.java:30: warning: use of default constructor, which does not provide a comment
[WARNING] public abstract class Times {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/Times.java:44: warning: no comment
[WARNING] public static Times atLeast(int times) {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/Times.java:40: warning: no comment
[WARNING] public static Times atLeastOnce() {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/Times.java:52: warning: no comment
[WARNING] public static Times atMost(int times) {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/Times.java:36: warning: no comment
[WARNING] public static Times exactly(int times) {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/Times.java:32: warning: no comment
[WARNING] public static Times exactlyOnce() {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/Times.java:56: warning: no comment
[WARNING] public abstract EvaluationResult matches(int number);
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/Times.java:48: warning: no comment
[WARNING] public static Times never() {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/Times.java:120: warning: no comment
[WARNING] public EvaluationResult(boolean success, String message){
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/Times.java:116: warning: no comment
[WARNING] public static EvaluationResult fail(String message, Object... values){
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/Times.java:129: warning: no comment
[WARNING] public String getMessage() {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/Times.java:125: warning: no comment
[WARNING] public boolean isSuccess() {
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/Times.java:112: warning: no comment
[WARNING] public static EvaluationResult success(){
[WARNING] ^
[WARNING] /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/java/kong/unirest/core/UnirestAssertion.java:32: warning: no comment
[WARNING] public UnirestAssertion(String base, Object... args){
[WARNING] ^
[WARNING] 45 warnings
[INFO] Building jar: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/target/unirest-modules-mocks-4.8.2-SNAPSHOT-javadoc.jar
[INFO] 
[INFO] --------------------< com.konghq:unirest-bdd-tests >--------------------
[INFO] Building unirest-bdd-tests 4.8.2-SNAPSHOT                          [7/8]
[INFO]   from unirest-bdd-tests/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-bdd-tests ---
[INFO] Updating license headers...
[WARNING] Unknown file extension: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/src/test/resources/spidey.pdf
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-bdd-tests ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/target/jacoco.exec
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ unirest-bdd-tests ---
[INFO] skip non existing resourceDirectory /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/src/main/resources
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ unirest-bdd-tests ---
[INFO] No sources to compile
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-bdd-tests ---
[INFO] Rendering content with org.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-bdd-tests ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ unirest-bdd-tests ---
[INFO] Copying 11 resources from src/test/resources to target/test-classes
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ unirest-bdd-tests ---
[INFO] Recompiling the module because of changed dependency.
[INFO] Compiling 81 source files with javac [forked debug target 11] to target/test-classes
[INFO] 
[INFO] --- surefire:3.5.4:test (default-test) @ unirest-bdd-tests ---
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF-8
[INFO] Running kong.unirest.core.EventSerializationTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.112 s -- in kong.unirest.core.EventSerializationTest
[INFO] Running kong.unirest.core.JsonPatchItemTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in kong.unirest.core.JsonPatchItemTest
[INFO] Running kong.unirest.core.CookieParsingTest
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.025 s -- in kong.unirest.core.CookieParsingTest
[INFO] Running kong.unirest.core.JsonNodeTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in kong.unirest.core.JsonNodeTest
[INFO] Running BehaviorTests.AsObjectTest
[main] INFO io.javalin.Javalin - Starting Javalin ...
[main] INFO org.eclipse.jetty.server.Server - jetty-11.0.25; built: 2025-03-13T00:15:57.301Z; git: a2e9fae3ad8320f2a713d4fa29bba356a99d1295; jvm 25.0.2+10-69
[main] INFO org.eclipse.jetty.server.session.DefaultSessionIdManager - Session workerName=node0
[main] INFO org.eclipse.jetty.server.handler.ContextHandler - Started o.e.j.s.ServletContextHandler@7342e05d{/,null,AVAILABLE}
[main] INFO org.eclipse.jetty.server.AbstractConnector - Started ServerConnector@47fbc56{HTTP/1.1, (http/1.1)}{0.0.0.0:4567}
[main] INFO org.eclipse.jetty.server.Server - Started Server@7be71476{STARTING}[11.0.25,sto=0] @537ms
[main] INFO io.javalin.Javalin - 
       __                  ___           _____
      / /___ __   ______ _/ (_)___      / ___/
 __  / / __ `/ | / / __ `/ / / __ \    / __ \
/ /_/ / /_/ /| |/ / /_/ / / / / / /   / /_/ /
\____/\__,_/ |___/\__,_/_/_/_/ /_/    \____/

       https://javalin.io/documentation

[main] INFO io.javalin.Javalin - Javalin started in 73ms \o/
[main] INFO io.javalin.Javalin - Static file handler added: StaticFileConfig(hostedPath=/, directory=public/, location=CLASSPATH, precompress=false, aliasCheck=null, headers={Cache-Control=max-age=0}, skipFileFunction=Function1<jakarta.servlet.http.HttpServletRequest, java.lang.Boolean>, mimeTypes={}, roles=[]). File system location: 'file:///Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/target/test-classes/public/'
[main] INFO io.javalin.Javalin - Listening on http://localhost:4567/
[main] INFO io.javalin.Javalin - You are running Javalin 6.7.0 (released June 22, 2025. Your Javalin version is 312 days old. Consider checking for a newer version.).
[INFO] Tests run: 15, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.308 s -- in BehaviorTests.AsObjectTest
[INFO] Running BehaviorTests.JacksonObjectMapperTest
actualStr = {"requestId":"d04ace0f-e06c-49fb-811f-356b1f9dfdb5","headers":{"headers":{}},"multiformparts":[],"params":{},"body":null,"url":null,"queryString":null,"method":null,"routeParams":{},"contentType":null,"jsonPatches":[{"op":"add","path":"/foo","value":"bar"},{"op":"add","path":"/baz","value":"qux"}],"status":null,"cookies":{}}
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in BehaviorTests.JacksonObjectMapperTest
[INFO] Running BehaviorTests.CachingAlternativeTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in BehaviorTests.CachingAlternativeTest
[INFO] Running BehaviorTests.RetryTest
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.320 s -- in BehaviorTests.RetryTest
[INFO] Running BehaviorTests.AsFileTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.039 s -- in BehaviorTests.AsFileTest
[INFO] Running BehaviorTests.AsGenericTypeTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in BehaviorTests.AsGenericTypeTest
[INFO] Running BehaviorTests.CustomClientTest
Mockito is currently self-attaching to enable the inline-mock-maker. This will no longer work in future releases of the JDK. Please add Mockito as an agent to your build as described in Mockito's documentation: https://javadoc.io/doc/org.mockito/mockito-core/latest/org.mockito/org/mockito/Mockito.html#0.3
OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended
WARNING: A Java agent has been loaded dynamically (/Users/chikodilichukwu/.m2/repository/net/bytebuddy/byte-buddy-agent/1.17.7/byte-buddy-agent-1.17.7.jar)
WARNING: If a serviceability tool is in use, please run with -XX:+EnableDynamicAgentLoading to hide this warning
WARNING: If a serviceability tool is not in use, please run with -Djdk.instrument.traceUsage for more information
WARNING: Dynamic loading of agents will be disallowed by default in a future release
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.336 s -- in BehaviorTests.CustomClientTest
[INFO] Running BehaviorTests.MetricsTest
[WARNING] Tests run: 11, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.066 s -- in BehaviorTests.MetricsTest
[INFO] Running BehaviorTests.SSEAsyncTest
[WARNING] Tests run: 5, Failures: 0, Errors: 0, Skipped: 5, Time elapsed: 0 s -- in BehaviorTests.SSEAsyncTest
[INFO] Running BehaviorTests.GZipTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in BehaviorTests.GZipTest
[INFO] Running BehaviorTests.CookieTest
[INFO] Tests run: 15, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.049 s -- in BehaviorTests.CookieTest
[INFO] Running BehaviorTests.ExecutorTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in BehaviorTests.ExecutorTests
[INFO] Running BehaviorTests.ObjectFunctionalTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in BehaviorTests.ObjectFunctionalTest
[INFO] Running BehaviorTests.RetryAsyncTest
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.149 s -- in BehaviorTests.RetryAsyncTest
[INFO] Running BehaviorTests.UploadProgressTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.086 s -- in BehaviorTests.UploadProgressTest
[INFO] Running BehaviorTests.CachingTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.023 s -- in BehaviorTests.CachingTest
[INFO] Running BehaviorTests.AsBytesTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in BehaviorTests.AsBytesTest
[INFO] Running BehaviorTests.BaseUrlTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in BehaviorTests.BaseUrlTest
[INFO] Running BehaviorTests.PathParamTest
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.021 s -- in BehaviorTests.PathParamTest
[INFO] Running BehaviorTests.RawUrlTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in BehaviorTests.RawUrlTest
[INFO] Running BehaviorTests.PostRequestHandlersTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in BehaviorTests.PostRequestHandlersTest
[INFO] Running BehaviorTests.HostsHeaderTest
[WARNING] Tests run: 3, Failures: 0, Errors: 0, Skipped: 2, Time elapsed: 0.001 s -- in BehaviorTests.HostsHeaderTest
[INFO] Running BehaviorTests.MultiPartFormPostingTest
[INFO] Tests run: 33, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.183 s -- in BehaviorTests.MultiPartFormPostingTest
[INFO] Running BehaviorTests.AsJsonTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in BehaviorTests.AsJsonTest
[INFO] Running BehaviorTests.JsonCoreTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in BehaviorTests.JsonCoreTest
[INFO] Running BehaviorTests.InputStreamTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in BehaviorTests.InputStreamTest
[INFO] Running BehaviorTests.ProxyTest
[WARNING] Tests run: 6, Failures: 0, Errors: 0, Skipped: 6, Time elapsed: 0 s -- in BehaviorTests.ProxyTest
[INFO] Running BehaviorTests.WebsocketTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.070 s -- in BehaviorTests.WebsocketTest
[INFO] Running BehaviorTests.HeaderTest
[WARNING] Tests run: 28, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.041 s -- in BehaviorTests.HeaderTest
[INFO] Running BehaviorTests.JsonPatchTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.020 s -- in BehaviorTests.JsonPatchTest
[INFO] Running BehaviorTests.CertificateTests
[WARNING] Tests run: 17, Failures: 0, Errors: 0, Skipped: 17, Time elapsed: 0 s -- in BehaviorTests.CertificateTests
[INFO] Running BehaviorTests.QueryStringTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.023 s -- in BehaviorTests.QueryStringTest
[INFO] Running BehaviorTests.AsEmptyTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in BehaviorTests.AsEmptyTest
[INFO] Running BehaviorTests.ErrorParsingTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in BehaviorTests.ErrorParsingTest
[INFO] Running BehaviorTests.ConsumerTest
......................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.076 s -- in BehaviorTests.ConsumerTest
[INFO] Running BehaviorTests.DefectTest
[WARNING] Tests run: 3, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.006 s -- in BehaviorTests.DefectTest
[INFO] Running BehaviorTests.RedirectHandlingTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in BehaviorTests.RedirectHandlingTest
[INFO] Running BehaviorTests.HeaderAssertsTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in BehaviorTests.HeaderAssertsTest
[INFO] Running BehaviorTests.VerbTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.020 s -- in BehaviorTests.VerbTest
[INFO] Running BehaviorTests.UniBodyPostingTest
[INFO] Tests run: 18, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.017 s -- in BehaviorTests.UniBodyPostingTest
[INFO] Running BehaviorTests.ResponseHeaderTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in BehaviorTests.ResponseHeaderTest
[INFO] Running BehaviorTests.AsStringTest
[WARNING] Tests run: 11, Failures: 0, Errors: 0, Skipped: 2, Time elapsed: 0.011 s -- in BehaviorTests.AsStringTest
[INFO] Running BehaviorTests.SSEStreamTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in BehaviorTests.SSEStreamTest
[INFO] Running BehaviorTests.FormPostingTest
[INFO] Tests run: 11, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in BehaviorTests.FormPostingTest
[INFO] Running BehaviorTests.AuthenticatorTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in BehaviorTests.AuthenticatorTest
[INFO] Running BehaviorTests.BodyLogSummaryTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in BehaviorTests.BodyLogSummaryTest
[INFO] Running BehaviorTests.AsPagedTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.020 s -- in BehaviorTests.AsPagedTest
[INFO] Running BehaviorTests.CustomObjectMapperTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.017 s -- in BehaviorTests.CustomObjectMapperTest
[INFO] Running BehaviorTests.GenericMappingTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in BehaviorTests.GenericMappingTest
[INFO] Running BehaviorTests.CallbackFutureTest
[WARNING] Tests run: 5, Failures: 0, Errors: 0, Skipped: 3, Time elapsed: 0.005 s -- in BehaviorTests.CallbackFutureTest
[INFO] Running BehaviorTests.TimeoutTest
[WARNING] Tests run: 4, Failures: 0, Errors: 0, Skipped: 2, Time elapsed: 0.013 s -- in BehaviorTests.TimeoutTest
[INFO] Running BehaviorTests.InterceptorTest
[INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.025 s -- in BehaviorTests.InterceptorTest
[INFO] Running BehaviorTests.DownloadProgressTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in BehaviorTests.DownloadProgressTest
[INFO] Running BehaviorTests.Http2Test
[WARNING] Tests run: 5, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.008 s -- in BehaviorTests.Http2Test
[INFO] 
[INFO] Results:
[INFO] 
[WARNING] Tests run: 418, Failures: 0, Errors: 0, Skipped: 41
[INFO] 
[INFO] 
[INFO] --- jar:3.1.0:jar (default-jar) @ unirest-bdd-tests ---
[WARNING] JAR will be empty - no content was marked for inclusion!
[INFO] Building jar: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/target/unirest-bdd-tests-4.8.2-SNAPSHOT.jar
[INFO] 
[INFO] >>> source:3.3.1:jar (attach-sources) > generate-sources @ unirest-bdd-tests >>>
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-bdd-tests ---
[INFO] Updating license headers...
[WARNING] Unknown file extension: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/src/test/resources/spidey.pdf
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-bdd-tests ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/target/jacoco.exec
[INFO] 
[INFO] <<< source:3.3.1:jar (attach-sources) < generate-sources @ unirest-bdd-tests <<<
[INFO] 
[INFO] 
[INFO] --- source:3.3.1:jar (attach-sources) @ unirest-bdd-tests ---
[INFO] No sources in project. Archive not created.
[INFO] 
[INFO] --- javadoc:3.8.0:jar (attach-javadocs) @ unirest-bdd-tests ---
[INFO] 
[INFO] --------------------< com.konghq:unirest-java-bom >---------------------
[INFO] Building unirest-java-bom 4.8.2-SNAPSHOT                           [8/8]
[INFO]   from unirest-java-bom/pom.xml
[INFO] --------------------------------[ pom ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-java-bom ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-java-bom ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-java-bom/target/jacoco.exec
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-java-bom ---
[INFO] Skipping org.apache.maven.plugins:maven-checkstyle-plugin:3.6.0:checkstyle report goal
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-java-bom ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] >>> source:3.3.1:jar (attach-sources) > generate-sources @ unirest-java-bom >>>
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-java-bom ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-java-bom ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-java-bom/target/jacoco.exec
[INFO] 
[INFO] <<< source:3.3.1:jar (attach-sources) < generate-sources @ unirest-java-bom <<<
[INFO] 
[INFO] 
[INFO] --- source:3.3.1:jar (attach-sources) @ unirest-java-bom ---
[INFO] 
[INFO] --- javadoc:3.8.0:jar (attach-javadocs) @ unirest-java-bom ---
[INFO] Not executing Javadoc as the project is not a Java classpath-capable package
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Summary for unirest 4.8.2-SNAPSHOT:
[INFO] 
[INFO] unirest ............................................ SUCCESS [  0.754 s]
[INFO] unirest-java-core .................................. SUCCESS [  3.323 s]
[INFO] unirest-modules-gson ............................... SUCCESS [  1.852 s]
[INFO] unirest-modules-jackson ............................ SUCCESS [  1.811 s]
[INFO] unirest-modules-jackson-legacy ..................... SUCCESS [  1.798 s]
[INFO] unirest-modules-mocks .............................. SUCCESS [  2.432 s]
[INFO] unirest-bdd-tests .................................. SUCCESS [  6.807 s]
[INFO] unirest-java-bom ................................... SUCCESS [  0.018 s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  18.917 s
[INFO] Finished at: 2026-04-30T17:09:10-04:00
[INFO] ------------------------------------------------------------------------


12. MVN VERIFY 
/bin/sh /Applications/IntelliJ IDEA.app/Contents/plugins/maven/lib/maven3/bin/mvn -Didea.version=2025.3.1.1 -Dmaven.ext.class.path=/Applications/IntelliJ IDEA.app/Contents/plugins/maven/lib/maven-event-listener.jar -Djansi.passthrough=true -Dstyle.color=always -Dmaven.repo.local=/Users/chikodilichukwu/.m2/repository verify -f pom.xml
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF-8
WARNING: A terminally deprecated method in sun.misc.Unsafe has been called
WARNING: sun.misc.Unsafe::staticFieldBase has been called by com.google.inject.internal.aop.HiddenClassDefiner (file:/Applications/IntelliJ%20IDEA.app/Contents/plugins/maven/lib/maven3/lib/guice-5.1.0-classes.jar)
WARNING: Please consider reporting this to the maintainers of class com.google.inject.internal.aop.HiddenClassDefiner
WARNING: sun.misc.Unsafe::staticFieldBase will be removed in a future release
[INFO] Scanning for projects...
[INFO] Inspecting build with total of 8 modules
[INFO] Installing Central Publishing features
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Build Order:
[INFO] 
[INFO] unirest                                                            [pom]
[INFO] unirest-java-core                                                  [jar]
[INFO] unirest-modules-gson                                               [jar]
[INFO] unirest-modules-jackson                                            [jar]
[INFO] unirest-modules-jackson-legacy                                     [jar]
[INFO] unirest-modules-mocks                                              [jar]
[INFO] unirest-bdd-tests                                                  [jar]
[INFO] unirest-java-bom                                                   [pom]
[INFO] 
[INFO] -------------------< com.konghq:unirest-java-parent >-------------------
[INFO] Building unirest 4.8.2-SNAPSHOT                                    [1/8]
[INFO]   from pom.xml
[INFO] --------------------------------[ pom ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-java-parent ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-java-parent ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/target/jacoco.exec
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-java-parent ---
[INFO] Skipping org.apache.maven.plugins:maven-checkstyle-plugin:3.6.0:checkstyle report goal
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-java-parent ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] >>> source:3.3.1:jar (attach-sources) > generate-sources @ unirest-java-parent >>>
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-java-parent ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-java-parent ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/target/jacoco.exec
[INFO] 
[INFO] <<< source:3.3.1:jar (attach-sources) < generate-sources @ unirest-java-parent <<<
[INFO] 
[INFO] 
[INFO] --- source:3.3.1:jar (attach-sources) @ unirest-java-parent ---
[INFO] 
[INFO] --- javadoc:3.8.0:jar (attach-javadocs) @ unirest-java-parent ---
[INFO] Not executing Javadoc as the project is not a Java classpath-capable package
[INFO] 
[INFO] --- jacoco:0.8.12:report (default-report) @ unirest-java-parent ---
[INFO] Skipping JaCoCo execution due to missing execution data file.
[INFO] 
[INFO] --- jacoco:0.8.12:check (default-check) @ unirest-java-parent ---
[INFO] Skipping JaCoCo execution due to missing execution data file:/Users/chikodilichukwu/Documents/GitHub/unirest-java/target/jacoco.exec
[INFO] 
[INFO] --------------------< com.konghq:unirest-java-core >--------------------
[INFO] Building unirest-java-core 4.8.2-SNAPSHOT                          [2/8]
[INFO]   from unirest/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-java-core ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-java-core ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/target/jacoco.exec
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ unirest-java-core ---
[INFO] skip non existing resourceDirectory /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/resources
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ unirest-java-core ---
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-java-core ---
[INFO] Rendering content with org.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-java-core ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ unirest-java-core ---
[INFO] Copying 2 resources from src/test/resources to target/test-classes
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ unirest-java-core ---
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] --- surefire:3.5.4:test (default-test) @ unirest-java-core ---
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF-8
[INFO] Running kong.unirest.core.UtilTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.043 s -- in kong.unirest.core.UtilTest
[INFO] Running kong.unirest.core.UriFormatterTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in kong.unirest.core.UriFormatterTest
[INFO] Running kong.unirest.core.HeadersTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in kong.unirest.core.HeadersTest
[INFO] Running kong.unirest.core.BodyTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in kong.unirest.core.BodyTest
[INFO] Running kong.unirest.core.CompoundInterceptorTest
Mockito is currently self-attaching to enable the inline-mock-maker. This will no longer work in future releases of the JDK. Please add Mockito as an agent to your build as described in Mockito's documentation: https://javadoc.io/doc/org.mockito/mockito-core/latest/org.mockito/org/mockito/Mockito.html#0.3
OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended
WARNING: A Java agent has been loaded dynamically (/Users/chikodilichukwu/.m2/repository/net/bytebuddy/byte-buddy-agent/1.17.7/byte-buddy-agent-1.17.7.jar)
WARNING: If a serviceability tool is in use, please run with -XX:+EnableDynamicAgentLoading to hide this warning
WARNING: If a serviceability tool is not in use, please run with -Djdk.instrument.traceUsage for more information
WARNING: Dynamic loading of agents will be disallowed by default in a future release
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.419 s -- in kong.unirest.core.CompoundInterceptorTest
[INFO] Running kong.unirest.core.RequestFactoryTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.031 s -- in kong.unirest.core.RequestFactoryTest
[INFO] Running kong.unirest.core.InputStreamPartTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in kong.unirest.core.InputStreamPartTest
[INFO] Running kong.unirest.core.UniByteArrayBodyTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in kong.unirest.core.UniByteArrayBodyTest
[INFO] Running kong.unirest.core.PagedListTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.016 s -- in kong.unirest.core.PagedListTest
[INFO] Running kong.unirest.core.java.SseResponseHandlerTest
[INFO] Tests run: 11, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 s -- in kong.unirest.core.java.SseResponseHandlerTest
[INFO] Running kong.unirest.core.ConfigTest
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.084 s -- in kong.unirest.core.ConfigTest
[INFO] Running kong.unirest.core.BaseRequestTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in kong.unirest.core.BaseRequestTest
[INFO] Running kong.unirest.core.ResponseUtilsTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in kong.unirest.core.ResponseUtilsTest
[INFO] Running kong.unirest.core.UnirestInstanceTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in kong.unirest.core.UnirestInstanceTest
[INFO] Running kong.unirest.core.ParamPartTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in kong.unirest.core.ParamPartTest
[INFO] Running kong.unirest.core.json.CoreFactoryTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in kong.unirest.core.json.CoreFactoryTest
[INFO] Running kong.unirest.core.ByteArrayPartTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.unirest.core.ByteArrayPartTest
[INFO] Running kong.unirest.core.CacheManagerTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in kong.unirest.core.CacheManagerTest
[INFO] Running kong.unirest.core.FilePartTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in kong.unirest.core.FilePartTest
[INFO] Running kong.unirest.core.MonitorWrapperTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in kong.unirest.core.MonitorWrapperTest
[INFO] Running kong.unirest.core.PathTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.unirest.core.PathTest
[INFO] Running kong.unirest.core.HeaderEntryTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in kong.unirest.core.HeaderEntryTest
[INFO] Running kong.unirest.core.HttpMethodTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in kong.unirest.core.HttpMethodTest
[INFO] Running kong.unirest.core.UnibodyStringTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.unirest.core.UnibodyStringTest
[INFO] Running kong.unirest.core.RetryStrategyTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in kong.unirest.core.RetryStrategyTest
[INFO] Running kong.unirest.core.ContentTypeTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.unirest.core.ContentTypeTest
[INFO] Running kong.unirest.core.ClientFactoryTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in kong.unirest.core.ClientFactoryTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 125, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] --- jar:3.1.0:jar (default-jar) @ unirest-java-core ---
[INFO] 
[INFO] >>> source:3.3.1:jar (attach-sources) > generate-sources @ unirest-java-core >>>
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-java-core ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-java-core ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/target/jacoco.exec
[INFO] 
[INFO] <<< source:3.3.1:jar (attach-sources) < generate-sources @ unirest-java-core <<<
[INFO] 
[INFO] 
[INFO] --- source:3.3.1:jar (attach-sources) @ unirest-java-core ---
[INFO] 
[INFO] --- javadoc:3.8.0:jar (attach-javadocs) @ unirest-java-core ---
[INFO] Skipping javadoc generation, everything is up to date.
[INFO] Building jar: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/target/unirest-java-core-4.8.2-SNAPSHOT-javadoc.jar
[INFO] 
[INFO] --- jacoco:0.8.12:report (default-report) @ unirest-java-core ---
[INFO] Skipping JaCoCo execution due to missing execution data file.
[INFO] 
[INFO] --- jacoco:0.8.12:check (default-check) @ unirest-java-core ---
[INFO] Skipping JaCoCo execution due to missing execution data file:/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/target/jacoco.exec
[INFO] 
[INFO] ------------------< com.konghq:unirest-modules-gson >-------------------
[INFO] Building unirest-modules-gson 4.8.2-SNAPSHOT                       [3/8]
[INFO]   from unirest-modules-gson/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-gson ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-gson ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/target/jacoco.exec
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ unirest-modules-gson ---
[INFO] Copying 1 resource from src/main/resources to target/classes
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ unirest-modules-gson ---
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-modules-gson ---
[INFO] Rendering content with org.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-modules-gson ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ unirest-modules-gson ---
[INFO] Copying 1 resource from src/test/resources to target/test-classes
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ unirest-modules-gson ---
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] --- surefire:3.5.4:test (default-test) @ unirest-modules-gson ---
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF-8
[INFO] Running kong.unirest.modules.gson.JsonObjectMapperTest
[INFO] Tests run: 27, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.063 s -- in kong.unirest.modules.gson.JsonObjectMapperTest
[INFO] Running kong.unirest.modules.gson.JSONPointerTest
[INFO] Tests run: 23, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 s -- in kong.unirest.modules.gson.JSONPointerTest
[INFO] Running kong.unirest.modules.gson.GsonCoreFactoryTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in kong.unirest.modules.gson.GsonCoreFactoryTest
[INFO] Running kong.unirest.modules.gson.JSONObjectTest
[INFO] Tests run: 55, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.033 s -- in kong.unirest.modules.gson.JSONObjectTest
[INFO] Running kong.unirest.modules.gson.JSONArrayTest
[INFO] Tests run: 38, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in kong.unirest.modules.gson.JSONArrayTest
[INFO] Running kong.unirest.modules.gson.GsonObjectMapperTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.unirest.modules.gson.GsonObjectMapperTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 150, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] --- jar:3.1.0:jar (default-jar) @ unirest-modules-gson ---
[INFO] 
[INFO] >>> source:3.3.1:jar (attach-sources) > generate-sources @ unirest-modules-gson >>>
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-gson ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-gson ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/target/jacoco.exec
[INFO] 
[INFO] <<< source:3.3.1:jar (attach-sources) < generate-sources @ unirest-modules-gson <<<
[INFO] 
[INFO] 
[INFO] --- source:3.3.1:jar (attach-sources) @ unirest-modules-gson ---
[INFO] 
[INFO] --- javadoc:3.8.0:jar (attach-javadocs) @ unirest-modules-gson ---
[INFO] Skipping javadoc generation, everything is up to date.
[INFO] Building jar: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/target/unirest-modules-gson-4.8.2-SNAPSHOT-javadoc.jar
[INFO] 
[INFO] --- jacoco:0.8.12:report (default-report) @ unirest-modules-gson ---
[INFO] Skipping JaCoCo execution due to missing execution data file.
[INFO] 
[INFO] --- jacoco:0.8.12:check (default-check) @ unirest-modules-gson ---
[INFO] Skipping JaCoCo execution due to missing execution data file:/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/target/jacoco.exec
[INFO] 
[INFO] -----------------< com.konghq:unirest-modules-jackson >-----------------
[INFO] Building unirest-modules-jackson 4.8.2-SNAPSHOT                    [4/8]
[INFO]   from unirest-modules-jackson/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-jackson ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-jackson ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson/target/jacoco.exec
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ unirest-modules-jackson ---
[INFO] Copying 1 resource from src/main/resources to target/classes
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ unirest-modules-jackson ---
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-modules-jackson ---
[INFO] Rendering content with org.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-modules-jackson ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ unirest-modules-jackson ---
[INFO] Copying 1 resource from src/test/resources to target/test-classes
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ unirest-modules-jackson ---
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] --- surefire:3.5.4:test (default-test) @ unirest-modules-jackson ---
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF-8
[INFO] Running kong.unirest.modules.jackson.JacksonObjectMapperTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.111 s -- in kong.unirest.modules.jackson.JacksonObjectMapperTest
[INFO] Running kong.unirest.modules.jackson.JacksonTimeTests
[INFO] Tests run: 25, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.030 s -- in kong.unirest.modules.jackson.JacksonTimeTests
[INFO] Running kong.unirest.modules.jackson.JSONPointerTest
[INFO] Tests run: 23, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 s -- in kong.unirest.modules.jackson.JSONPointerTest
[INFO] Running kong.unirest.modules.jackson.JSONObjectTest
[INFO] Tests run: 55, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.034 s -- in kong.unirest.modules.jackson.JSONObjectTest
[INFO] Running kong.unirest.modules.jackson.JSONArrayTest
[INFO] Tests run: 38, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in kong.unirest.modules.jackson.JSONArrayTest
[INFO] Running kong.unirest.modules.jackson.JacksonCoreFactoryTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in kong.unirest.modules.jackson.JacksonCoreFactoryTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 148, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] --- jar:3.1.0:jar (default-jar) @ unirest-modules-jackson ---
[INFO] 
[INFO] >>> source:3.3.1:jar (attach-sources) > generate-sources @ unirest-modules-jackson >>>
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-jackson ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-jackson ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson/target/jacoco.exec
[INFO] 
[INFO] <<< source:3.3.1:jar (attach-sources) < generate-sources @ unirest-modules-jackson <<<
[INFO] 
[INFO] 
[INFO] --- source:3.3.1:jar (attach-sources) @ unirest-modules-jackson ---
[INFO] 
[INFO] --- javadoc:3.8.0:jar (attach-javadocs) @ unirest-modules-jackson ---
[INFO] Skipping javadoc generation, everything is up to date.
[INFO] Building jar: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson/target/unirest-modules-jackson-4.8.2-SNAPSHOT-javadoc.jar
[INFO] 
[INFO] --- jacoco:0.8.12:report (default-report) @ unirest-modules-jackson ---
[INFO] Skipping JaCoCo execution due to missing execution data file.
[INFO] 
[INFO] --- jacoco:0.8.12:check (default-check) @ unirest-modules-jackson ---
[INFO] Skipping JaCoCo execution due to missing execution data file:/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson/target/jacoco.exec
[INFO] 
[INFO] -------------< com.konghq:unirest-modules-jackson-legacy >--------------
[INFO] Building unirest-modules-jackson-legacy 4.8.2-SNAPSHOT             [5/8]
[INFO]   from unirest-modules-jackson-legacy/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-jackson-legacy ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-jackson-legacy ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson-legacy/target/jacoco.exec
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ unirest-modules-jackson-legacy ---
[INFO] Copying 1 resource from src/main/resources to target/classes
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ unirest-modules-jackson-legacy ---
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-modules-jackson-legacy ---
[INFO] Rendering content with org.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-modules-jackson-legacy ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ unirest-modules-jackson-legacy ---
[INFO] Copying 1 resource from src/test/resources to target/test-classes
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ unirest-modules-jackson-legacy ---
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] --- surefire:3.5.4:test (default-test) @ unirest-modules-jackson-legacy ---
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF-8
[INFO] Running kong.unirest.modules.jackson2.JacksonObjectMapperTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.103 s -- in kong.unirest.modules.jackson2.JacksonObjectMapperTest
[INFO] Running kong.unirest.modules.jackson2.JacksonTimeTests
[INFO] Tests run: 25, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.033 s -- in kong.unirest.modules.jackson2.JacksonTimeTests
[INFO] Running kong.unirest.modules.jackson2.JSONPointerTest
[INFO] Tests run: 23, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 s -- in kong.unirest.modules.jackson2.JSONPointerTest
[INFO] Running kong.unirest.modules.jackson2.JSONObjectTest
[INFO] Tests run: 55, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.031 s -- in kong.unirest.modules.jackson2.JSONObjectTest
[INFO] Running kong.unirest.modules.jackson2.JSONArrayTest
[INFO] Tests run: 38, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in kong.unirest.modules.jackson2.JSONArrayTest
[INFO] Running kong.unirest.modules.jackson2.JacksonCoreFactoryTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in kong.unirest.modules.jackson2.JacksonCoreFactoryTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 148, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] --- jar:3.1.0:jar (default-jar) @ unirest-modules-jackson-legacy ---
[INFO] 
[INFO] >>> source:3.3.1:jar (attach-sources) > generate-sources @ unirest-modules-jackson-legacy >>>
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-jackson-legacy ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-jackson-legacy ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson-legacy/target/jacoco.exec
[INFO] 
[INFO] <<< source:3.3.1:jar (attach-sources) < generate-sources @ unirest-modules-jackson-legacy <<<
[INFO] 
[INFO] 
[INFO] --- source:3.3.1:jar (attach-sources) @ unirest-modules-jackson-legacy ---
[INFO] 
[INFO] --- javadoc:3.8.0:jar (attach-javadocs) @ unirest-modules-jackson-legacy ---
[INFO] Skipping javadoc generation, everything is up to date.
[INFO] Building jar: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson-legacy/target/unirest-modules-jackson-legacy-4.8.2-SNAPSHOT-javadoc.jar
[INFO] 
[INFO] --- jacoco:0.8.12:report (default-report) @ unirest-modules-jackson-legacy ---
[INFO] Skipping JaCoCo execution due to missing execution data file.
[INFO] 
[INFO] --- jacoco:0.8.12:check (default-check) @ unirest-modules-jackson-legacy ---
[INFO] Skipping JaCoCo execution due to missing execution data file:/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson-legacy/target/jacoco.exec
[INFO] 
[INFO] ------------------< com.konghq:unirest-modules-mocks >------------------
[INFO] Building unirest-modules-mocks 4.8.2-SNAPSHOT                      [6/8]
[INFO]   from unirest-modules-mocks/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-mocks ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-mocks ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/target/jacoco.exec
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ unirest-modules-mocks ---
[INFO] skip non existing resourceDirectory /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/resources
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ unirest-modules-mocks ---
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-modules-mocks ---
[INFO] Rendering content with org.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-modules-mocks ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ unirest-modules-mocks ---
[INFO] skip non existing resourceDirectory /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/test/resources
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ unirest-modules-mocks ---
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] --- surefire:3.5.4:test (default-test) @ unirest-modules-mocks ---
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF-8
[INFO] Running kong.tests.RegistrationTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.057 s -- in kong.tests.RegistrationTest
[INFO] Running kong.tests.MetricsTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in kong.tests.MetricsTest
[INFO] Running kong.tests.MockClientInterceptorIssueTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in kong.tests.MockClientInterceptorIssueTest
[INFO] Running kong.tests.AsyncTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.tests.AsyncTest
[INFO] Running kong.tests.MockWebSocketTest
Mockito is currently self-attaching to enable the inline-mock-maker. This will no longer work in future releases of the JDK. Please add Mockito as an agent to your build as described in Mockito's documentation: https://javadoc.io/doc/org.mockito/mockito-core/latest/org.mockito/org/mockito/Mockito.html#0.3
OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended
WARNING: A Java agent has been loaded dynamically (/Users/chikodilichukwu/.m2/repository/net/bytebuddy/byte-buddy-agent/1.17.7/byte-buddy-agent-1.17.7.jar)
WARNING: If a serviceability tool is in use, please run with -XX:+EnableDynamicAgentLoading to hide this warning
WARNING: If a serviceability tool is not in use, please run with -Djdk.instrument.traceUsage for more information
WARNING: Dynamic loading of agents will be disallowed by default in a future release
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.324 s -- in kong.tests.MockWebSocketTest
[INFO] Running kong.tests.RawResponseTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in kong.tests.RawResponseTest
[INFO] Running kong.tests.VerifyTimesTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in kong.tests.VerifyTimesTest
[INFO] Running kong.tests.ResponseHandlerTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in kong.tests.ResponseHandlerTest
[INFO] Running kong.tests.DefultResponseTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 s -- in kong.tests.DefultResponseTest
[INFO] Running kong.tests.ExpectedResponseTest
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.017 s -- in kong.tests.ExpectedResponseTest
[INFO] Running kong.tests.MultipleExpectsTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in kong.tests.MultipleExpectsTest
[INFO] Running kong.tests.ErrorTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.tests.ErrorTest
[INFO] Running kong.tests.AssertTest
[INFO] Tests run: 22, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in kong.tests.AssertTest
[INFO] Running kong.tests.BodyMatchingTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in kong.tests.BodyMatchingTest
[INFO] Running kong.tests.DocumentationExamplesTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in kong.tests.DocumentationExamplesTest
[INFO] Running kong.unirest.core.TimesTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in kong.unirest.core.TimesTest
[INFO] Running kong.unirest.core.MockWebSocketResponseTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in kong.unirest.core.MockWebSocketResponseTest
[INFO] Running kong.unirest.core.MockListenerTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in kong.unirest.core.MockListenerTest
[INFO] Running kong.unirest.core.MockResponseTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.unirest.core.MockResponseTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 105, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] --- jar:3.1.0:jar (default-jar) @ unirest-modules-mocks ---
[INFO] 
[INFO] >>> source:3.3.1:jar (attach-sources) > generate-sources @ unirest-modules-mocks >>>
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-mocks ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-mocks ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/target/jacoco.exec
[INFO] 
[INFO] <<< source:3.3.1:jar (attach-sources) < generate-sources @ unirest-modules-mocks <<<
[INFO] 
[INFO] 
[INFO] --- source:3.3.1:jar (attach-sources) @ unirest-modules-mocks ---
[INFO] 
[INFO] --- javadoc:3.8.0:jar (attach-javadocs) @ unirest-modules-mocks ---
[INFO] Skipping javadoc generation, everything is up to date.
[INFO] Building jar: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/target/unirest-modules-mocks-4.8.2-SNAPSHOT-javadoc.jar
[INFO] 
[INFO] --- jacoco:0.8.12:report (default-report) @ unirest-modules-mocks ---
[INFO] Skipping JaCoCo execution due to missing execution data file.
[INFO] 
[INFO] --- jacoco:0.8.12:check (default-check) @ unirest-modules-mocks ---
[INFO] Skipping JaCoCo execution due to missing execution data file:/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/target/jacoco.exec
[INFO] 
[INFO] --------------------< com.konghq:unirest-bdd-tests >--------------------
[INFO] Building unirest-bdd-tests 4.8.2-SNAPSHOT                          [7/8]
[INFO]   from unirest-bdd-tests/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-bdd-tests ---
[INFO] Updating license headers...
[WARNING] Unknown file extension: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/src/test/resources/spidey.pdf
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-bdd-tests ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/target/jacoco.exec
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ unirest-bdd-tests ---
[INFO] skip non existing resourceDirectory /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/src/main/resources
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ unirest-bdd-tests ---
[INFO] No sources to compile
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-bdd-tests ---
[INFO] Rendering content with org.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-bdd-tests ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ unirest-bdd-tests ---
[INFO] Copying 11 resources from src/test/resources to target/test-classes
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ unirest-bdd-tests ---
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] --- surefire:3.5.4:test (default-test) @ unirest-bdd-tests ---
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF-8
[INFO] Running kong.unirest.core.EventSerializationTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.112 s -- in kong.unirest.core.EventSerializationTest
[INFO] Running kong.unirest.core.JsonPatchItemTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in kong.unirest.core.JsonPatchItemTest
[INFO] Running kong.unirest.core.CookieParsingTest
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.023 s -- in kong.unirest.core.CookieParsingTest
[INFO] Running kong.unirest.core.JsonNodeTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in kong.unirest.core.JsonNodeTest
[INFO] Running BehaviorTests.AsObjectTest
[main] INFO io.javalin.Javalin - Starting Javalin ...
[main] INFO org.eclipse.jetty.server.Server - jetty-11.0.25; built: 2025-03-13T00:15:57.301Z; git: a2e9fae3ad8320f2a713d4fa29bba356a99d1295; jvm 25.0.2+10-69
[main] INFO org.eclipse.jetty.server.session.DefaultSessionIdManager - Session workerName=node0
[main] INFO org.eclipse.jetty.server.handler.ContextHandler - Started o.e.j.s.ServletContextHandler@7342e05d{/,null,AVAILABLE}
[main] INFO org.eclipse.jetty.server.AbstractConnector - Started ServerConnector@47fbc56{HTTP/1.1, (http/1.1)}{0.0.0.0:4567}
[main] INFO org.eclipse.jetty.server.Server - Started Server@7be71476{STARTING}[11.0.25,sto=0] @549ms
[main] INFO io.javalin.Javalin - 
       __                  ___           _____
      / /___ __   ______ _/ (_)___      / ___/
 __  / / __ `/ | / / __ `/ / / __ \    / __ \
/ /_/ / /_/ /| |/ / /_/ / / / / / /   / /_/ /
\____/\__,_/ |___/\__,_/_/_/_/ /_/    \____/

       https://javalin.io/documentation

[main] INFO io.javalin.Javalin - Javalin started in 69ms \o/
[main] INFO io.javalin.Javalin - Static file handler added: StaticFileConfig(hostedPath=/, directory=public/, location=CLASSPATH, precompress=false, aliasCheck=null, headers={Cache-Control=max-age=0}, skipFileFunction=Function1<jakarta.servlet.http.HttpServletRequest, java.lang.Boolean>, mimeTypes={}, roles=[]). File system location: 'file:///Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/target/test-classes/public/'
[main] INFO io.javalin.Javalin - Listening on http://localhost:4567/
[main] INFO io.javalin.Javalin - You are running Javalin 6.7.0 (released June 22, 2025. Your Javalin version is 312 days old. Consider checking for a newer version.).
[INFO] Tests run: 15, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.308 s -- in BehaviorTests.AsObjectTest
[INFO] Running BehaviorTests.JacksonObjectMapperTest
actualStr = {"requestId":"c89eed48-7382-4bf1-a98c-edf575892c3d","headers":{"headers":{}},"multiformparts":[],"params":{},"body":null,"url":null,"queryString":null,"method":null,"routeParams":{},"contentType":null,"jsonPatches":[{"op":"add","path":"/foo","value":"bar"},{"op":"add","path":"/baz","value":"qux"}],"status":null,"cookies":{}}
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in BehaviorTests.JacksonObjectMapperTest
[INFO] Running BehaviorTests.CachingAlternativeTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.017 s -- in BehaviorTests.CachingAlternativeTest
[INFO] Running BehaviorTests.RetryTest
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.322 s -- in BehaviorTests.RetryTest
[INFO] Running BehaviorTests.AsFileTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.039 s -- in BehaviorTests.AsFileTest
[INFO] Running BehaviorTests.AsGenericTypeTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in BehaviorTests.AsGenericTypeTest
[INFO] Running BehaviorTests.CustomClientTest
Mockito is currently self-attaching to enable the inline-mock-maker. This will no longer work in future releases of the JDK. Please add Mockito as an agent to your build as described in Mockito's documentation: https://javadoc.io/doc/org.mockito/mockito-core/latest/org.mockito/org/mockito/Mockito.html#0.3
OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended
WARNING: A Java agent has been loaded dynamically (/Users/chikodilichukwu/.m2/repository/net/bytebuddy/byte-buddy-agent/1.17.7/byte-buddy-agent-1.17.7.jar)
WARNING: If a serviceability tool is in use, please run with -XX:+EnableDynamicAgentLoading to hide this warning
WARNING: If a serviceability tool is not in use, please run with -Djdk.instrument.traceUsage for more information
WARNING: Dynamic loading of agents will be disallowed by default in a future release
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.317 s -- in BehaviorTests.CustomClientTest
[INFO] Running BehaviorTests.MetricsTest
[WARNING] Tests run: 11, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.066 s -- in BehaviorTests.MetricsTest
[INFO] Running BehaviorTests.SSEAsyncTest
[WARNING] Tests run: 5, Failures: 0, Errors: 0, Skipped: 5, Time elapsed: 0 s -- in BehaviorTests.SSEAsyncTest
[INFO] Running BehaviorTests.GZipTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in BehaviorTests.GZipTest
[INFO] Running BehaviorTests.CookieTest
[INFO] Tests run: 15, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.043 s -- in BehaviorTests.CookieTest
[INFO] Running BehaviorTests.ExecutorTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in BehaviorTests.ExecutorTests
[INFO] Running BehaviorTests.ObjectFunctionalTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in BehaviorTests.ObjectFunctionalTest
[INFO] Running BehaviorTests.RetryAsyncTest
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.143 s -- in BehaviorTests.RetryAsyncTest
[INFO] Running BehaviorTests.UploadProgressTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.086 s -- in BehaviorTests.UploadProgressTest
[INFO] Running BehaviorTests.CachingTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.023 s -- in BehaviorTests.CachingTest
[INFO] Running BehaviorTests.AsBytesTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 s -- in BehaviorTests.AsBytesTest
[INFO] Running BehaviorTests.BaseUrlTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in BehaviorTests.BaseUrlTest
[INFO] Running BehaviorTests.PathParamTest
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.023 s -- in BehaviorTests.PathParamTest
[INFO] Running BehaviorTests.RawUrlTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in BehaviorTests.RawUrlTest
[INFO] Running BehaviorTests.PostRequestHandlersTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in BehaviorTests.PostRequestHandlersTest
[INFO] Running BehaviorTests.HostsHeaderTest
[WARNING] Tests run: 3, Failures: 0, Errors: 0, Skipped: 2, Time elapsed: 0.001 s -- in BehaviorTests.HostsHeaderTest
[INFO] Running BehaviorTests.MultiPartFormPostingTest
[INFO] Tests run: 33, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.187 s -- in BehaviorTests.MultiPartFormPostingTest
[INFO] Running BehaviorTests.AsJsonTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in BehaviorTests.AsJsonTest
[INFO] Running BehaviorTests.JsonCoreTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in BehaviorTests.JsonCoreTest
[INFO] Running BehaviorTests.InputStreamTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in BehaviorTests.InputStreamTest
[INFO] Running BehaviorTests.ProxyTest
[WARNING] Tests run: 6, Failures: 0, Errors: 0, Skipped: 6, Time elapsed: 0 s -- in BehaviorTests.ProxyTest
[INFO] Running BehaviorTests.WebsocketTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.067 s -- in BehaviorTests.WebsocketTest
[INFO] Running BehaviorTests.HeaderTest
[WARNING] Tests run: 28, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.045 s -- in BehaviorTests.HeaderTest
[INFO] Running BehaviorTests.JsonPatchTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.021 s -- in BehaviorTests.JsonPatchTest
[INFO] Running BehaviorTests.CertificateTests
[WARNING] Tests run: 17, Failures: 0, Errors: 0, Skipped: 17, Time elapsed: 0 s -- in BehaviorTests.CertificateTests
[INFO] Running BehaviorTests.QueryStringTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.023 s -- in BehaviorTests.QueryStringTest
[INFO] Running BehaviorTests.AsEmptyTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in BehaviorTests.AsEmptyTest
[INFO] Running BehaviorTests.ErrorParsingTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 s -- in BehaviorTests.ErrorParsingTest
[INFO] Running BehaviorTests.ConsumerTest
....................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.079 s -- in BehaviorTests.ConsumerTest
[INFO] Running BehaviorTests.DefectTest
[WARNING] Tests run: 3, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.005 s -- in BehaviorTests.DefectTest
[INFO] Running BehaviorTests.RedirectHandlingTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in BehaviorTests.RedirectHandlingTest
[INFO] Running BehaviorTests.HeaderAssertsTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in BehaviorTests.HeaderAssertsTest
[INFO] Running BehaviorTests.VerbTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in BehaviorTests.VerbTest
[INFO] Running BehaviorTests.UniBodyPostingTest
[INFO] Tests run: 18, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.016 s -- in BehaviorTests.UniBodyPostingTest
[INFO] Running BehaviorTests.ResponseHeaderTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in BehaviorTests.ResponseHeaderTest
[INFO] Running BehaviorTests.AsStringTest
[WARNING] Tests run: 11, Failures: 0, Errors: 0, Skipped: 2, Time elapsed: 0.012 s -- in BehaviorTests.AsStringTest
[INFO] Running BehaviorTests.SSEStreamTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in BehaviorTests.SSEStreamTest
[INFO] Running BehaviorTests.FormPostingTest
[INFO] Tests run: 11, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in BehaviorTests.FormPostingTest
[INFO] Running BehaviorTests.AuthenticatorTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in BehaviorTests.AuthenticatorTest
[INFO] Running BehaviorTests.BodyLogSummaryTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in BehaviorTests.BodyLogSummaryTest
[INFO] Running BehaviorTests.AsPagedTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.020 s -- in BehaviorTests.AsPagedTest
[INFO] Running BehaviorTests.CustomObjectMapperTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 s -- in BehaviorTests.CustomObjectMapperTest
[INFO] Running BehaviorTests.GenericMappingTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in BehaviorTests.GenericMappingTest
[INFO] Running BehaviorTests.CallbackFutureTest
[WARNING] Tests run: 5, Failures: 0, Errors: 0, Skipped: 3, Time elapsed: 0.005 s -- in BehaviorTests.CallbackFutureTest
[INFO] Running BehaviorTests.TimeoutTest
[WARNING] Tests run: 4, Failures: 0, Errors: 0, Skipped: 2, Time elapsed: 0.014 s -- in BehaviorTests.TimeoutTest
[INFO] Running BehaviorTests.InterceptorTest
[INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.027 s -- in BehaviorTests.InterceptorTest
[INFO] Running BehaviorTests.DownloadProgressTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in BehaviorTests.DownloadProgressTest
[INFO] Running BehaviorTests.Http2Test
[WARNING] Tests run: 5, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.007 s -- in BehaviorTests.Http2Test
[INFO] 
[INFO] Results:
[INFO] 
[WARNING] Tests run: 418, Failures: 0, Errors: 0, Skipped: 41
[INFO] 
[INFO] 
[INFO] --- jar:3.1.0:jar (default-jar) @ unirest-bdd-tests ---
[WARNING] JAR will be empty - no content was marked for inclusion!
[INFO] 
[INFO] >>> source:3.3.1:jar (attach-sources) > generate-sources @ unirest-bdd-tests >>>
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-bdd-tests ---
[INFO] Updating license headers...
[WARNING] Unknown file extension: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/src/test/resources/spidey.pdf
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-bdd-tests ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/target/jacoco.exec
[INFO] 
[INFO] <<< source:3.3.1:jar (attach-sources) < generate-sources @ unirest-bdd-tests <<<
[INFO] 
[INFO] 
[INFO] --- source:3.3.1:jar (attach-sources) @ unirest-bdd-tests ---
[INFO] No sources in project. Archive not created.
[INFO] 
[INFO] --- javadoc:3.8.0:jar (attach-javadocs) @ unirest-bdd-tests ---
[INFO] 
[INFO] --- jacoco:0.8.12:report (default-report) @ unirest-bdd-tests ---
[INFO] Skipping JaCoCo execution due to missing execution data file.
[INFO] 
[INFO] --- jacoco:0.8.12:check (default-check) @ unirest-bdd-tests ---
[INFO] Skipping JaCoCo execution due to missing execution data file:/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/target/jacoco.exec
[INFO] 
[INFO] --------------------< com.konghq:unirest-java-bom >---------------------
[INFO] Building unirest-java-bom 4.8.2-SNAPSHOT                           [8/8]
[INFO]   from unirest-java-bom/pom.xml
[INFO] --------------------------------[ pom ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-java-bom ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-java-bom ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-java-bom/target/jacoco.exec
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-java-bom ---
[INFO] Skipping org.apache.maven.plugins:maven-checkstyle-plugin:3.6.0:checkstyle report goal
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-java-bom ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] >>> source:3.3.1:jar (attach-sources) > generate-sources @ unirest-java-bom >>>
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-java-bom ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-java-bom ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-java-bom/target/jacoco.exec
[INFO] 
[INFO] <<< source:3.3.1:jar (attach-sources) < generate-sources @ unirest-java-bom <<<
[INFO] 
[INFO] 
[INFO] --- source:3.3.1:jar (attach-sources) @ unirest-java-bom ---
[INFO] 
[INFO] --- javadoc:3.8.0:jar (attach-javadocs) @ unirest-java-bom ---
[INFO] Not executing Javadoc as the project is not a Java classpath-capable package
[INFO] 
[INFO] --- jacoco:0.8.12:report (default-report) @ unirest-java-bom ---
[INFO] Skipping JaCoCo execution due to missing execution data file.
[INFO] 
[INFO] --- jacoco:0.8.12:check (default-check) @ unirest-java-bom ---
[INFO] Skipping JaCoCo execution due to missing execution data file:/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-java-bom/target/jacoco.exec
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Summary for unirest 4.8.2-SNAPSHOT:
[INFO] 
[INFO] unirest ............................................ SUCCESS [  0.827 s]
[INFO] unirest-java-core .................................. SUCCESS [  1.799 s]
[INFO] unirest-modules-gson ............................... SUCCESS [  0.505 s]
[INFO] unirest-modules-jackson ............................ SUCCESS [  0.579 s]
[INFO] unirest-modules-jackson-legacy ..................... SUCCESS [  0.571 s]
[INFO] unirest-modules-mocks .............................. SUCCESS [  1.169 s]
[INFO] unirest-bdd-tests .................................. SUCCESS [  5.984 s]
[INFO] unirest-java-bom ................................... SUCCESS [  0.018 s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  11.580 s
[INFO] Finished at: 2026-04-30T17:09:36-04:00
[INFO] ------------------------------------------------------------------------



MVN INSTALL 
/bin/sh /Applications/IntelliJ IDEA.app/Contents/plugins/maven/lib/maven3/bin/mvn -Didea.version=2025.3.1.1 -Dmaven.ext.class.path=/Applications/IntelliJ IDEA.app/Contents/plugins/maven/lib/maven-event-listener.jar -Djansi.passthrough=true -Dstyle.color=always -Dmaven.repo.local=/Users/chikodilichukwu/.m2/repository install -f pom.xml
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF-8
WARNING: A terminally deprecated method in sun.misc.Unsafe has been called
WARNING: sun.misc.Unsafe::staticFieldBase has been called by com.google.inject.internal.aop.HiddenClassDefiner (file:/Applications/IntelliJ%20IDEA.app/Contents/plugins/maven/lib/maven3/lib/guice-5.1.0-classes.jar)
WARNING: Please consider reporting this to the maintainers of class com.google.inject.internal.aop.HiddenClassDefiner
WARNING: sun.misc.Unsafe::staticFieldBase will be removed in a future release
[INFO] Scanning for projects...
[INFO] Inspecting build with total of 8 modules
[INFO] Installing Central Publishing features
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Build Order:
[INFO] 
[INFO] unirest                                                            [pom]
[INFO] unirest-java-core                                                  [jar]
[INFO] unirest-modules-gson                                               [jar]
[INFO] unirest-modules-jackson                                            [jar]
[INFO] unirest-modules-jackson-legacy                                     [jar]
[INFO] unirest-modules-mocks                                              [jar]
[INFO] unirest-bdd-tests                                                  [jar]
[INFO] unirest-java-bom                                                   [pom]
[INFO] 
[INFO] -------------------< com.konghq:unirest-java-parent >-------------------
[INFO] Building unirest 4.8.2-SNAPSHOT                                    [1/8]
[INFO]   from pom.xml
[INFO] --------------------------------[ pom ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-java-parent ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-java-parent ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/target/jacoco.exec
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-java-parent ---
[INFO] Skipping org.apache.maven.plugins:maven-checkstyle-plugin:3.6.0:checkstyle report goal
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-java-parent ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] >>> source:3.3.1:jar (attach-sources) > generate-sources @ unirest-java-parent >>>
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-java-parent ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-java-parent ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/target/jacoco.exec
[INFO] 
[INFO] <<< source:3.3.1:jar (attach-sources) < generate-sources @ unirest-java-parent <<<
[INFO] 
[INFO] 
[INFO] --- source:3.3.1:jar (attach-sources) @ unirest-java-parent ---
[INFO] 
[INFO] --- javadoc:3.8.0:jar (attach-javadocs) @ unirest-java-parent ---
[INFO] Not executing Javadoc as the project is not a Java classpath-capable package
[INFO] 
[INFO] --- jacoco:0.8.12:report (default-report) @ unirest-java-parent ---
[INFO] Skipping JaCoCo execution due to missing execution data file.
[INFO] 
[INFO] --- jacoco:0.8.12:check (default-check) @ unirest-java-parent ---
[INFO] Skipping JaCoCo execution due to missing execution data file:/Users/chikodilichukwu/Documents/GitHub/unirest-java/target/jacoco.exec
[INFO] 
[INFO] --- install:3.1.2:install (default-install) @ unirest-java-parent ---
[INFO] Installing /Users/chikodilichukwu/Documents/GitHub/unirest-java/pom.xml to /Users/chikodilichukwu/.m2/repository/com/konghq/unirest-java-parent/4.8.2-SNAPSHOT/unirest-java-parent-4.8.2-SNAPSHOT.pom
[INFO] 
[INFO] --------------------< com.konghq:unirest-java-core >--------------------
[INFO] Building unirest-java-core 4.8.2-SNAPSHOT                          [2/8]
[INFO]   from unirest/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-java-core ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-java-core ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/target/jacoco.exec
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ unirest-java-core ---
[INFO] skip non existing resourceDirectory /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/src/main/resources
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ unirest-java-core ---
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-java-core ---
[INFO] Rendering content with org.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-java-core ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ unirest-java-core ---
[INFO] Copying 2 resources from src/test/resources to target/test-classes
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ unirest-java-core ---
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] --- surefire:3.5.4:test (default-test) @ unirest-java-core ---
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF-8
[INFO] Running kong.unirest.core.UtilTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.045 s -- in kong.unirest.core.UtilTest
[INFO] Running kong.unirest.core.UriFormatterTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in kong.unirest.core.UriFormatterTest
[INFO] Running kong.unirest.core.HeadersTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in kong.unirest.core.HeadersTest
[INFO] Running kong.unirest.core.BodyTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in kong.unirest.core.BodyTest
[INFO] Running kong.unirest.core.CompoundInterceptorTest
Mockito is currently self-attaching to enable the inline-mock-maker. This will no longer work in future releases of the JDK. Please add Mockito as an agent to your build as described in Mockito's documentation: https://javadoc.io/doc/org.mockito/mockito-core/latest/org.mockito/org/mockito/Mockito.html#0.3
OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended
WARNING: A Java agent has been loaded dynamically (/Users/chikodilichukwu/.m2/repository/net/bytebuddy/byte-buddy-agent/1.17.7/byte-buddy-agent-1.17.7.jar)
WARNING: If a serviceability tool is in use, please run with -XX:+EnableDynamicAgentLoading to hide this warning
WARNING: If a serviceability tool is not in use, please run with -Djdk.instrument.traceUsage for more information
WARNING: Dynamic loading of agents will be disallowed by default in a future release
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.437 s -- in kong.unirest.core.CompoundInterceptorTest
[INFO] Running kong.unirest.core.RequestFactoryTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.032 s -- in kong.unirest.core.RequestFactoryTest
[INFO] Running kong.unirest.core.InputStreamPartTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.unirest.core.InputStreamPartTest
[INFO] Running kong.unirest.core.UniByteArrayBodyTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.unirest.core.UniByteArrayBodyTest
[INFO] Running kong.unirest.core.PagedListTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 s -- in kong.unirest.core.PagedListTest
[INFO] Running kong.unirest.core.java.SseResponseHandlerTest
[INFO] Tests run: 11, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.021 s -- in kong.unirest.core.java.SseResponseHandlerTest
[INFO] Running kong.unirest.core.ConfigTest
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.092 s -- in kong.unirest.core.ConfigTest
[INFO] Running kong.unirest.core.BaseRequestTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in kong.unirest.core.BaseRequestTest
[INFO] Running kong.unirest.core.ResponseUtilsTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in kong.unirest.core.ResponseUtilsTest
[INFO] Running kong.unirest.core.UnirestInstanceTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in kong.unirest.core.UnirestInstanceTest
[INFO] Running kong.unirest.core.ParamPartTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in kong.unirest.core.ParamPartTest
[INFO] Running kong.unirest.core.json.CoreFactoryTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in kong.unirest.core.json.CoreFactoryTest
[INFO] Running kong.unirest.core.ByteArrayPartTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in kong.unirest.core.ByteArrayPartTest
[INFO] Running kong.unirest.core.CacheManagerTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in kong.unirest.core.CacheManagerTest
[INFO] Running kong.unirest.core.FilePartTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in kong.unirest.core.FilePartTest
[INFO] Running kong.unirest.core.MonitorWrapperTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in kong.unirest.core.MonitorWrapperTest
[INFO] Running kong.unirest.core.PathTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in kong.unirest.core.PathTest
[INFO] Running kong.unirest.core.HeaderEntryTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.unirest.core.HeaderEntryTest
[INFO] Running kong.unirest.core.HttpMethodTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in kong.unirest.core.HttpMethodTest
[INFO] Running kong.unirest.core.UnibodyStringTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.unirest.core.UnibodyStringTest
[INFO] Running kong.unirest.core.RetryStrategyTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in kong.unirest.core.RetryStrategyTest
[INFO] Running kong.unirest.core.ContentTypeTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in kong.unirest.core.ContentTypeTest
[INFO] Running kong.unirest.core.ClientFactoryTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.unirest.core.ClientFactoryTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 125, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] --- jar:3.1.0:jar (default-jar) @ unirest-java-core ---
[INFO] 
[INFO] >>> source:3.3.1:jar (attach-sources) > generate-sources @ unirest-java-core >>>
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-java-core ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-java-core ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/target/jacoco.exec
[INFO] 
[INFO] <<< source:3.3.1:jar (attach-sources) < generate-sources @ unirest-java-core <<<
[INFO] 
[INFO] 
[INFO] --- source:3.3.1:jar (attach-sources) @ unirest-java-core ---
[INFO] 
[INFO] --- javadoc:3.8.0:jar (attach-javadocs) @ unirest-java-core ---
[INFO] Skipping javadoc generation, everything is up to date.
[INFO] Building jar: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/target/unirest-java-core-4.8.2-SNAPSHOT-javadoc.jar
[INFO] 
[INFO] --- jacoco:0.8.12:report (default-report) @ unirest-java-core ---
[INFO] Skipping JaCoCo execution due to missing execution data file.
[INFO] 
[INFO] --- jacoco:0.8.12:check (default-check) @ unirest-java-core ---
[INFO] Skipping JaCoCo execution due to missing execution data file:/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/target/jacoco.exec
[INFO] 
[INFO] --- install:3.1.2:install (default-install) @ unirest-java-core ---
[INFO] Installing /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/pom.xml to /Users/chikodilichukwu/.m2/repository/com/konghq/unirest-java-core/4.8.2-SNAPSHOT/unirest-java-core-4.8.2-SNAPSHOT.pom
[INFO] Installing /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/target/unirest-java-core-4.8.2-SNAPSHOT.jar to /Users/chikodilichukwu/.m2/repository/com/konghq/unirest-java-core/4.8.2-SNAPSHOT/unirest-java-core-4.8.2-SNAPSHOT.jar
[INFO] Installing /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/target/unirest-java-core-4.8.2-SNAPSHOT-sources.jar to /Users/chikodilichukwu/.m2/repository/com/konghq/unirest-java-core/4.8.2-SNAPSHOT/unirest-java-core-4.8.2-SNAPSHOT-sources.jar
[INFO] Installing /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest/target/unirest-java-core-4.8.2-SNAPSHOT-javadoc.jar to /Users/chikodilichukwu/.m2/repository/com/konghq/unirest-java-core/4.8.2-SNAPSHOT/unirest-java-core-4.8.2-SNAPSHOT-javadoc.jar
[INFO] 
[INFO] ------------------< com.konghq:unirest-modules-gson >-------------------
[INFO] Building unirest-modules-gson 4.8.2-SNAPSHOT                       [3/8]
[INFO]   from unirest-modules-gson/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-gson ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-gson ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/target/jacoco.exec
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ unirest-modules-gson ---
[INFO] Copying 1 resource from src/main/resources to target/classes
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ unirest-modules-gson ---
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-modules-gson ---
[INFO] Rendering content with org.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-modules-gson ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ unirest-modules-gson ---
[INFO] Copying 1 resource from src/test/resources to target/test-classes
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ unirest-modules-gson ---
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] --- surefire:3.5.4:test (default-test) @ unirest-modules-gson ---
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF-8
[INFO] Running kong.unirest.modules.gson.JsonObjectMapperTest
[INFO] Tests run: 27, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.062 s -- in kong.unirest.modules.gson.JsonObjectMapperTest
[INFO] Running kong.unirest.modules.gson.JSONPointerTest
[INFO] Tests run: 23, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 s -- in kong.unirest.modules.gson.JSONPointerTest
[INFO] Running kong.unirest.modules.gson.GsonCoreFactoryTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in kong.unirest.modules.gson.GsonCoreFactoryTest
[INFO] Running kong.unirest.modules.gson.JSONObjectTest
[INFO] Tests run: 55, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.036 s -- in kong.unirest.modules.gson.JSONObjectTest
[INFO] Running kong.unirest.modules.gson.JSONArrayTest
[INFO] Tests run: 38, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in kong.unirest.modules.gson.JSONArrayTest
[INFO] Running kong.unirest.modules.gson.GsonObjectMapperTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in kong.unirest.modules.gson.GsonObjectMapperTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 150, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] --- jar:3.1.0:jar (default-jar) @ unirest-modules-gson ---
[INFO] 
[INFO] >>> source:3.3.1:jar (attach-sources) > generate-sources @ unirest-modules-gson >>>
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-gson ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-gson ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/target/jacoco.exec
[INFO] 
[INFO] <<< source:3.3.1:jar (attach-sources) < generate-sources @ unirest-modules-gson <<<
[INFO] 
[INFO] 
[INFO] --- source:3.3.1:jar (attach-sources) @ unirest-modules-gson ---
[INFO] 
[INFO] --- javadoc:3.8.0:jar (attach-javadocs) @ unirest-modules-gson ---
[INFO] Skipping javadoc generation, everything is up to date.
[INFO] Building jar: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/target/unirest-modules-gson-4.8.2-SNAPSHOT-javadoc.jar
[INFO] 
[INFO] --- jacoco:0.8.12:report (default-report) @ unirest-modules-gson ---
[INFO] Skipping JaCoCo execution due to missing execution data file.
[INFO] 
[INFO] --- jacoco:0.8.12:check (default-check) @ unirest-modules-gson ---
[INFO] Skipping JaCoCo execution due to missing execution data file:/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/target/jacoco.exec
[INFO] 
[INFO] --- install:3.1.2:install (default-install) @ unirest-modules-gson ---
[INFO] Installing /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/pom.xml to /Users/chikodilichukwu/.m2/repository/com/konghq/unirest-modules-gson/4.8.2-SNAPSHOT/unirest-modules-gson-4.8.2-SNAPSHOT.pom
[INFO] Installing /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/target/unirest-modules-gson-4.8.2-SNAPSHOT.jar to /Users/chikodilichukwu/.m2/repository/com/konghq/unirest-modules-gson/4.8.2-SNAPSHOT/unirest-modules-gson-4.8.2-SNAPSHOT.jar
[INFO] Installing /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/target/unirest-modules-gson-4.8.2-SNAPSHOT-sources.jar to /Users/chikodilichukwu/.m2/repository/com/konghq/unirest-modules-gson/4.8.2-SNAPSHOT/unirest-modules-gson-4.8.2-SNAPSHOT-sources.jar
[INFO] Installing /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-gson/target/unirest-modules-gson-4.8.2-SNAPSHOT-javadoc.jar to /Users/chikodilichukwu/.m2/repository/com/konghq/unirest-modules-gson/4.8.2-SNAPSHOT/unirest-modules-gson-4.8.2-SNAPSHOT-javadoc.jar
[INFO] 
[INFO] -----------------< com.konghq:unirest-modules-jackson >-----------------
[INFO] Building unirest-modules-jackson 4.8.2-SNAPSHOT                    [4/8]
[INFO]   from unirest-modules-jackson/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-jackson ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-jackson ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson/target/jacoco.exec
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ unirest-modules-jackson ---
[INFO] Copying 1 resource from src/main/resources to target/classes
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ unirest-modules-jackson ---
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-modules-jackson ---
[INFO] Rendering content with org.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-modules-jackson ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ unirest-modules-jackson ---
[INFO] Copying 1 resource from src/test/resources to target/test-classes
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ unirest-modules-jackson ---
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] --- surefire:3.5.4:test (default-test) @ unirest-modules-jackson ---
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF-8
[INFO] Running kong.unirest.modules.jackson.JacksonObjectMapperTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.110 s -- in kong.unirest.modules.jackson.JacksonObjectMapperTest
[INFO] Running kong.unirest.modules.jackson.JacksonTimeTests
[INFO] Tests run: 25, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.030 s -- in kong.unirest.modules.jackson.JacksonTimeTests
[INFO] Running kong.unirest.modules.jackson.JSONPointerTest
[INFO] Tests run: 23, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in kong.unirest.modules.jackson.JSONPointerTest
[INFO] Running kong.unirest.modules.jackson.JSONObjectTest
[INFO] Tests run: 55, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.033 s -- in kong.unirest.modules.jackson.JSONObjectTest
[INFO] Running kong.unirest.modules.jackson.JSONArrayTest
[INFO] Tests run: 38, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in kong.unirest.modules.jackson.JSONArrayTest
[INFO] Running kong.unirest.modules.jackson.JacksonCoreFactoryTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in kong.unirest.modules.jackson.JacksonCoreFactoryTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 148, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] --- jar:3.1.0:jar (default-jar) @ unirest-modules-jackson ---
[INFO] 
[INFO] >>> source:3.3.1:jar (attach-sources) > generate-sources @ unirest-modules-jackson >>>
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-jackson ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-jackson ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson/target/jacoco.exec
[INFO] 
[INFO] <<< source:3.3.1:jar (attach-sources) < generate-sources @ unirest-modules-jackson <<<
[INFO] 
[INFO] 
[INFO] --- source:3.3.1:jar (attach-sources) @ unirest-modules-jackson ---
[INFO] 
[INFO] --- javadoc:3.8.0:jar (attach-javadocs) @ unirest-modules-jackson ---
[INFO] Skipping javadoc generation, everything is up to date.
[INFO] Building jar: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson/target/unirest-modules-jackson-4.8.2-SNAPSHOT-javadoc.jar
[INFO] 
[INFO] --- jacoco:0.8.12:report (default-report) @ unirest-modules-jackson ---
[INFO] Skipping JaCoCo execution due to missing execution data file.
[INFO] 
[INFO] --- jacoco:0.8.12:check (default-check) @ unirest-modules-jackson ---
[INFO] Skipping JaCoCo execution due to missing execution data file:/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson/target/jacoco.exec
[INFO] 
[INFO] --- install:3.1.2:install (default-install) @ unirest-modules-jackson ---
[INFO] Installing /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson/pom.xml to /Users/chikodilichukwu/.m2/repository/com/konghq/unirest-modules-jackson/4.8.2-SNAPSHOT/unirest-modules-jackson-4.8.2-SNAPSHOT.pom
[INFO] Installing /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson/target/unirest-modules-jackson-4.8.2-SNAPSHOT.jar to /Users/chikodilichukwu/.m2/repository/com/konghq/unirest-modules-jackson/4.8.2-SNAPSHOT/unirest-modules-jackson-4.8.2-SNAPSHOT.jar
[INFO] Installing /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson/target/unirest-modules-jackson-4.8.2-SNAPSHOT-sources.jar to /Users/chikodilichukwu/.m2/repository/com/konghq/unirest-modules-jackson/4.8.2-SNAPSHOT/unirest-modules-jackson-4.8.2-SNAPSHOT-sources.jar
[INFO] Installing /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson/target/unirest-modules-jackson-4.8.2-SNAPSHOT-javadoc.jar to /Users/chikodilichukwu/.m2/repository/com/konghq/unirest-modules-jackson/4.8.2-SNAPSHOT/unirest-modules-jackson-4.8.2-SNAPSHOT-javadoc.jar
[INFO] 
[INFO] -------------< com.konghq:unirest-modules-jackson-legacy >--------------
[INFO] Building unirest-modules-jackson-legacy 4.8.2-SNAPSHOT             [5/8]
[INFO]   from unirest-modules-jackson-legacy/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-jackson-legacy ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-jackson-legacy ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson-legacy/target/jacoco.exec
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ unirest-modules-jackson-legacy ---
[INFO] Copying 1 resource from src/main/resources to target/classes
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ unirest-modules-jackson-legacy ---
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-modules-jackson-legacy ---
[INFO] Rendering content with org.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-modules-jackson-legacy ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ unirest-modules-jackson-legacy ---
[INFO] Copying 1 resource from src/test/resources to target/test-classes
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ unirest-modules-jackson-legacy ---
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] --- surefire:3.5.4:test (default-test) @ unirest-modules-jackson-legacy ---
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF-8
[INFO] Running kong.unirest.modules.jackson2.JacksonObjectMapperTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.106 s -- in kong.unirest.modules.jackson2.JacksonObjectMapperTest
[INFO] Running kong.unirest.modules.jackson2.JacksonTimeTests
[INFO] Tests run: 25, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.032 s -- in kong.unirest.modules.jackson2.JacksonTimeTests
[INFO] Running kong.unirest.modules.jackson2.JSONPointerTest
[INFO] Tests run: 23, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 s -- in kong.unirest.modules.jackson2.JSONPointerTest
[INFO] Running kong.unirest.modules.jackson2.JSONObjectTest
[INFO] Tests run: 55, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.033 s -- in kong.unirest.modules.jackson2.JSONObjectTest
[INFO] Running kong.unirest.modules.jackson2.JSONArrayTest
[INFO] Tests run: 38, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 s -- in kong.unirest.modules.jackson2.JSONArrayTest
[INFO] Running kong.unirest.modules.jackson2.JacksonCoreFactoryTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in kong.unirest.modules.jackson2.JacksonCoreFactoryTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 148, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] --- jar:3.1.0:jar (default-jar) @ unirest-modules-jackson-legacy ---
[INFO] 
[INFO] >>> source:3.3.1:jar (attach-sources) > generate-sources @ unirest-modules-jackson-legacy >>>
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-jackson-legacy ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-jackson-legacy ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson-legacy/target/jacoco.exec
[INFO] 
[INFO] <<< source:3.3.1:jar (attach-sources) < generate-sources @ unirest-modules-jackson-legacy <<<
[INFO] 
[INFO] 
[INFO] --- source:3.3.1:jar (attach-sources) @ unirest-modules-jackson-legacy ---
[INFO] 
[INFO] --- javadoc:3.8.0:jar (attach-javadocs) @ unirest-modules-jackson-legacy ---
[INFO] Skipping javadoc generation, everything is up to date.
[INFO] Building jar: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson-legacy/target/unirest-modules-jackson-legacy-4.8.2-SNAPSHOT-javadoc.jar
[INFO] 
[INFO] --- jacoco:0.8.12:report (default-report) @ unirest-modules-jackson-legacy ---
[INFO] Skipping JaCoCo execution due to missing execution data file.
[INFO] 
[INFO] --- jacoco:0.8.12:check (default-check) @ unirest-modules-jackson-legacy ---
[INFO] Skipping JaCoCo execution due to missing execution data file:/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson-legacy/target/jacoco.exec
[INFO] 
[INFO] --- install:3.1.2:install (default-install) @ unirest-modules-jackson-legacy ---
[INFO] Installing /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson-legacy/pom.xml to /Users/chikodilichukwu/.m2/repository/com/konghq/unirest-modules-jackson-legacy/4.8.2-SNAPSHOT/unirest-modules-jackson-legacy-4.8.2-SNAPSHOT.pom
[INFO] Installing /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson-legacy/target/unirest-modules-jackson-legacy-4.8.2-SNAPSHOT.jar to /Users/chikodilichukwu/.m2/repository/com/konghq/unirest-modules-jackson-legacy/4.8.2-SNAPSHOT/unirest-modules-jackson-legacy-4.8.2-SNAPSHOT.jar
[INFO] Installing /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson-legacy/target/unirest-modules-jackson-legacy-4.8.2-SNAPSHOT-sources.jar to /Users/chikodilichukwu/.m2/repository/com/konghq/unirest-modules-jackson-legacy/4.8.2-SNAPSHOT/unirest-modules-jackson-legacy-4.8.2-SNAPSHOT-sources.jar
[INFO] Installing /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-jackson-legacy/target/unirest-modules-jackson-legacy-4.8.2-SNAPSHOT-javadoc.jar to /Users/chikodilichukwu/.m2/repository/com/konghq/unirest-modules-jackson-legacy/4.8.2-SNAPSHOT/unirest-modules-jackson-legacy-4.8.2-SNAPSHOT-javadoc.jar
[INFO] 
[INFO] ------------------< com.konghq:unirest-modules-mocks >------------------
[INFO] Building unirest-modules-mocks 4.8.2-SNAPSHOT                      [6/8]
[INFO]   from unirest-modules-mocks/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-mocks ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-mocks ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/target/jacoco.exec
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ unirest-modules-mocks ---
[INFO] skip non existing resourceDirectory /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/main/resources
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ unirest-modules-mocks ---
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-modules-mocks ---
[INFO] Rendering content with org.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-modules-mocks ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ unirest-modules-mocks ---
[INFO] skip non existing resourceDirectory /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/src/test/resources
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ unirest-modules-mocks ---
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] --- surefire:3.5.4:test (default-test) @ unirest-modules-mocks ---
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF-8
[INFO] Running kong.tests.RegistrationTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.057 s -- in kong.tests.RegistrationTest
[INFO] Running kong.tests.MetricsTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in kong.tests.MetricsTest
[INFO] Running kong.tests.MockClientInterceptorIssueTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in kong.tests.MockClientInterceptorIssueTest
[INFO] Running kong.tests.AsyncTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.tests.AsyncTest
[INFO] Running kong.tests.MockWebSocketTest
Mockito is currently self-attaching to enable the inline-mock-maker. This will no longer work in future releases of the JDK. Please add Mockito as an agent to your build as described in Mockito's documentation: https://javadoc.io/doc/org.mockito/mockito-core/latest/org.mockito/org/mockito/Mockito.html#0.3
WARNING: A Java agent has been loaded dynamically (/Users/chikodilichukwu/.m2/repository/net/bytebuddy/byte-buddy-agent/1.17.7/byte-buddy-agent-1.17.7.jar)
WARNING: If a serviceability tool is in use, please run with -XX:+EnableDynamicAgentLoading to hide this warning
WARNING: If a serviceability tool is not in use, please run with -Djdk.instrument.traceUsage for more information
WARNING: Dynamic loading of agents will be disallowed by default in a future release
OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.317 s -- in kong.tests.MockWebSocketTest
[INFO] Running kong.tests.RawResponseTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in kong.tests.RawResponseTest
[INFO] Running kong.tests.VerifyTimesTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in kong.tests.VerifyTimesTest
[INFO] Running kong.tests.ResponseHandlerTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.tests.ResponseHandlerTest
[INFO] Running kong.tests.DefultResponseTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 s -- in kong.tests.DefultResponseTest
[INFO] Running kong.tests.ExpectedResponseTest
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.017 s -- in kong.tests.ExpectedResponseTest
[INFO] Running kong.tests.MultipleExpectsTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in kong.tests.MultipleExpectsTest
[INFO] Running kong.tests.ErrorTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in kong.tests.ErrorTest
[INFO] Running kong.tests.AssertTest
[INFO] Tests run: 22, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in kong.tests.AssertTest
[INFO] Running kong.tests.BodyMatchingTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in kong.tests.BodyMatchingTest
[INFO] Running kong.tests.DocumentationExamplesTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in kong.tests.DocumentationExamplesTest
[INFO] Running kong.unirest.core.TimesTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.unirest.core.TimesTest
[INFO] Running kong.unirest.core.MockWebSocketResponseTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in kong.unirest.core.MockWebSocketResponseTest
[INFO] Running kong.unirest.core.MockListenerTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in kong.unirest.core.MockListenerTest
[INFO] Running kong.unirest.core.MockResponseTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in kong.unirest.core.MockResponseTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 105, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] --- jar:3.1.0:jar (default-jar) @ unirest-modules-mocks ---
[INFO] 
[INFO] >>> source:3.3.1:jar (attach-sources) > generate-sources @ unirest-modules-mocks >>>
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-modules-mocks ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-modules-mocks ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/target/jacoco.exec
[INFO] 
[INFO] <<< source:3.3.1:jar (attach-sources) < generate-sources @ unirest-modules-mocks <<<
[INFO] 
[INFO] 
[INFO] --- source:3.3.1:jar (attach-sources) @ unirest-modules-mocks ---
[INFO] 
[INFO] --- javadoc:3.8.0:jar (attach-javadocs) @ unirest-modules-mocks ---
[INFO] Skipping javadoc generation, everything is up to date.
[INFO] Building jar: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/target/unirest-modules-mocks-4.8.2-SNAPSHOT-javadoc.jar
[INFO] 
[INFO] --- jacoco:0.8.12:report (default-report) @ unirest-modules-mocks ---
[INFO] Skipping JaCoCo execution due to missing execution data file.
[INFO] 
[INFO] --- jacoco:0.8.12:check (default-check) @ unirest-modules-mocks ---
[INFO] Skipping JaCoCo execution due to missing execution data file:/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/target/jacoco.exec
[INFO] 
[INFO] --- install:3.1.2:install (default-install) @ unirest-modules-mocks ---
[INFO] Installing /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/pom.xml to /Users/chikodilichukwu/.m2/repository/com/konghq/unirest-modules-mocks/4.8.2-SNAPSHOT/unirest-modules-mocks-4.8.2-SNAPSHOT.pom
[INFO] Installing /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/target/unirest-modules-mocks-4.8.2-SNAPSHOT.jar to /Users/chikodilichukwu/.m2/repository/com/konghq/unirest-modules-mocks/4.8.2-SNAPSHOT/unirest-modules-mocks-4.8.2-SNAPSHOT.jar
[INFO] Installing /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/target/unirest-modules-mocks-4.8.2-SNAPSHOT-sources.jar to /Users/chikodilichukwu/.m2/repository/com/konghq/unirest-modules-mocks/4.8.2-SNAPSHOT/unirest-modules-mocks-4.8.2-SNAPSHOT-sources.jar
[INFO] Installing /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-modules-mocks/target/unirest-modules-mocks-4.8.2-SNAPSHOT-javadoc.jar to /Users/chikodilichukwu/.m2/repository/com/konghq/unirest-modules-mocks/4.8.2-SNAPSHOT/unirest-modules-mocks-4.8.2-SNAPSHOT-javadoc.jar
[INFO] 
[INFO] --------------------< com.konghq:unirest-bdd-tests >--------------------
[INFO] Building unirest-bdd-tests 4.8.2-SNAPSHOT                          [7/8]
[INFO]   from unirest-bdd-tests/pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-bdd-tests ---
[INFO] Updating license headers...
[WARNING] Unknown file extension: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/src/test/resources/spidey.pdf
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-bdd-tests ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/target/jacoco.exec
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ unirest-bdd-tests ---
[INFO] skip non existing resourceDirectory /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/src/main/resources
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ unirest-bdd-tests ---
[INFO] No sources to compile
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-bdd-tests ---
[INFO] Rendering content with org.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-bdd-tests ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ unirest-bdd-tests ---
[INFO] Copying 11 resources from src/test/resources to target/test-classes
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ unirest-bdd-tests ---
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] --- surefire:3.5.4:test (default-test) @ unirest-bdd-tests ---
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF-8
[INFO] Running kong.unirest.core.EventSerializationTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.107 s -- in kong.unirest.core.EventSerializationTest
[INFO] Running kong.unirest.core.JsonPatchItemTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in kong.unirest.core.JsonPatchItemTest
[INFO] Running kong.unirest.core.CookieParsingTest
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.023 s -- in kong.unirest.core.CookieParsingTest
[INFO] Running kong.unirest.core.JsonNodeTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in kong.unirest.core.JsonNodeTest
[INFO] Running BehaviorTests.AsObjectTest
[main] INFO io.javalin.Javalin - Starting Javalin ...
[main] INFO org.eclipse.jetty.server.Server - jetty-11.0.25; built: 2025-03-13T00:15:57.301Z; git: a2e9fae3ad8320f2a713d4fa29bba356a99d1295; jvm 25.0.2+10-69
[main] INFO org.eclipse.jetty.server.session.DefaultSessionIdManager - Session workerName=node0
[main] INFO org.eclipse.jetty.server.handler.ContextHandler - Started o.e.j.s.ServletContextHandler@7342e05d{/,null,AVAILABLE}
[main] INFO org.eclipse.jetty.server.AbstractConnector - Started ServerConnector@47fbc56{HTTP/1.1, (http/1.1)}{0.0.0.0:4567}
[main] INFO org.eclipse.jetty.server.Server - Started Server@7be71476{STARTING}[11.0.25,sto=0] @546ms
[main] INFO io.javalin.Javalin - 
       __                  ___           _____
      / /___ __   ______ _/ (_)___      / ___/
 __  / / __ `/ | / / __ `/ / / __ \    / __ \
/ /_/ / /_/ /| |/ / /_/ / / / / / /   / /_/ /
\____/\__,_/ |___/\__,_/_/_/_/ /_/    \____/

       https://javalin.io/documentation

[main] INFO io.javalin.Javalin - Javalin started in 72ms \o/
[main] INFO io.javalin.Javalin - Static file handler added: StaticFileConfig(hostedPath=/, directory=public/, location=CLASSPATH, precompress=false, aliasCheck=null, headers={Cache-Control=max-age=0}, skipFileFunction=Function1<jakarta.servlet.http.HttpServletRequest, java.lang.Boolean>, mimeTypes={}, roles=[]). File system location: 'file:///Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/target/test-classes/public/'
[main] INFO io.javalin.Javalin - Listening on http://localhost:4567/
[main] INFO io.javalin.Javalin - You are running Javalin 6.7.0 (released June 22, 2025. Your Javalin version is 312 days old. Consider checking for a newer version.).
[INFO] Tests run: 15, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.327 s -- in BehaviorTests.AsObjectTest
[INFO] Running BehaviorTests.JacksonObjectMapperTest
actualStr = {"requestId":"93eb304f-70c4-462b-b6a1-bc5c5876bbfe","headers":{"headers":{}},"multiformparts":[],"params":{},"body":null,"url":null,"queryString":null,"method":null,"routeParams":{},"contentType":null,"jsonPatches":[{"op":"add","path":"/foo","value":"bar"},{"op":"add","path":"/baz","value":"qux"}],"status":null,"cookies":{}}
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in BehaviorTests.JacksonObjectMapperTest
[INFO] Running BehaviorTests.CachingAlternativeTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in BehaviorTests.CachingAlternativeTest
[INFO] Running BehaviorTests.RetryTest
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.320 s -- in BehaviorTests.RetryTest
[INFO] Running BehaviorTests.AsFileTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.038 s -- in BehaviorTests.AsFileTest
[INFO] Running BehaviorTests.AsGenericTypeTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in BehaviorTests.AsGenericTypeTest
[INFO] Running BehaviorTests.CustomClientTest
Mockito is currently self-attaching to enable the inline-mock-maker. This will no longer work in future releases of the JDK. Please add Mockito as an agent to your build as described in Mockito's documentation: https://javadoc.io/doc/org.mockito/mockito-core/latest/org.mockito/org/mockito/Mockito.html#0.3
OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended
WARNING: A Java agent has been loaded dynamically (/Users/chikodilichukwu/.m2/repository/net/bytebuddy/byte-buddy-agent/1.17.7/byte-buddy-agent-1.17.7.jar)
WARNING: If a serviceability tool is in use, please run with -XX:+EnableDynamicAgentLoading to hide this warning
WARNING: If a serviceability tool is not in use, please run with -Djdk.instrument.traceUsage for more information
WARNING: Dynamic loading of agents will be disallowed by default in a future release
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.329 s -- in BehaviorTests.CustomClientTest
[INFO] Running BehaviorTests.MetricsTest
[WARNING] Tests run: 11, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.094 s -- in BehaviorTests.MetricsTest
[INFO] Running BehaviorTests.SSEAsyncTest
[WARNING] Tests run: 5, Failures: 0, Errors: 0, Skipped: 5, Time elapsed: 0 s -- in BehaviorTests.SSEAsyncTest
[INFO] Running BehaviorTests.GZipTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in BehaviorTests.GZipTest
[INFO] Running BehaviorTests.CookieTest
[INFO] Tests run: 15, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.039 s -- in BehaviorTests.CookieTest
[INFO] Running BehaviorTests.ExecutorTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in BehaviorTests.ExecutorTests
[INFO] Running BehaviorTests.ObjectFunctionalTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in BehaviorTests.ObjectFunctionalTest
[INFO] Running BehaviorTests.RetryAsyncTest
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.145 s -- in BehaviorTests.RetryAsyncTest
[INFO] Running BehaviorTests.UploadProgressTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.092 s -- in BehaviorTests.UploadProgressTest
[INFO] Running BehaviorTests.CachingTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.028 s -- in BehaviorTests.CachingTest
[INFO] Running BehaviorTests.AsBytesTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 s -- in BehaviorTests.AsBytesTest
[INFO] Running BehaviorTests.BaseUrlTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in BehaviorTests.BaseUrlTest
[INFO] Running BehaviorTests.PathParamTest
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.023 s -- in BehaviorTests.PathParamTest
[INFO] Running BehaviorTests.RawUrlTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in BehaviorTests.RawUrlTest
[INFO] Running BehaviorTests.PostRequestHandlersTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in BehaviorTests.PostRequestHandlersTest
[INFO] Running BehaviorTests.HostsHeaderTest
[WARNING] Tests run: 3, Failures: 0, Errors: 0, Skipped: 2, Time elapsed: 0.001 s -- in BehaviorTests.HostsHeaderTest
[INFO] Running BehaviorTests.MultiPartFormPostingTest
[INFO] Tests run: 33, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.193 s -- in BehaviorTests.MultiPartFormPostingTest
[INFO] Running BehaviorTests.AsJsonTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.021 s -- in BehaviorTests.AsJsonTest
[INFO] Running BehaviorTests.JsonCoreTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in BehaviorTests.JsonCoreTest
[INFO] Running BehaviorTests.InputStreamTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in BehaviorTests.InputStreamTest
[INFO] Running BehaviorTests.ProxyTest
[WARNING] Tests run: 6, Failures: 0, Errors: 0, Skipped: 6, Time elapsed: 0 s -- in BehaviorTests.ProxyTest
[INFO] Running BehaviorTests.WebsocketTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.074 s -- in BehaviorTests.WebsocketTest
[INFO] Running BehaviorTests.HeaderTest
[WARNING] Tests run: 28, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.037 s -- in BehaviorTests.HeaderTest
[INFO] Running BehaviorTests.JsonPatchTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.019 s -- in BehaviorTests.JsonPatchTest
[INFO] Running BehaviorTests.CertificateTests
[WARNING] Tests run: 17, Failures: 0, Errors: 0, Skipped: 17, Time elapsed: 0 s -- in BehaviorTests.CertificateTests
[INFO] Running BehaviorTests.QueryStringTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 s -- in BehaviorTests.QueryStringTest
[INFO] Running BehaviorTests.AsEmptyTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in BehaviorTests.AsEmptyTest
[INFO] Running BehaviorTests.ErrorParsingTest
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in BehaviorTests.ErrorParsingTest
[INFO] Running BehaviorTests.ConsumerTest
.................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.092 s -- in BehaviorTests.ConsumerTest
[INFO] Running BehaviorTests.DefectTest
[WARNING] Tests run: 3, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.004 s -- in BehaviorTests.DefectTest
[INFO] Running BehaviorTests.RedirectHandlingTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in BehaviorTests.RedirectHandlingTest
[INFO] Running BehaviorTests.HeaderAssertsTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in BehaviorTests.HeaderAssertsTest
[INFO] Running BehaviorTests.VerbTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in BehaviorTests.VerbTest
[INFO] Running BehaviorTests.UniBodyPostingTest
[INFO] Tests run: 18, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 s -- in BehaviorTests.UniBodyPostingTest
[INFO] Running BehaviorTests.ResponseHeaderTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in BehaviorTests.ResponseHeaderTest
[INFO] Running BehaviorTests.AsStringTest
[WARNING] Tests run: 11, Failures: 0, Errors: 0, Skipped: 2, Time elapsed: 0.011 s -- in BehaviorTests.AsStringTest
[INFO] Running BehaviorTests.SSEStreamTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in BehaviorTests.SSEStreamTest
[INFO] Running BehaviorTests.FormPostingTest
[INFO] Tests run: 11, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in BehaviorTests.FormPostingTest
[INFO] Running BehaviorTests.AuthenticatorTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in BehaviorTests.AuthenticatorTest
[INFO] Running BehaviorTests.BodyLogSummaryTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in BehaviorTests.BodyLogSummaryTest
[INFO] Running BehaviorTests.AsPagedTest
[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.020 s -- in BehaviorTests.AsPagedTest
[INFO] Running BehaviorTests.CustomObjectMapperTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.017 s -- in BehaviorTests.CustomObjectMapperTest
[INFO] Running BehaviorTests.GenericMappingTest
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in BehaviorTests.GenericMappingTest
[INFO] Running BehaviorTests.CallbackFutureTest
[WARNING] Tests run: 5, Failures: 0, Errors: 0, Skipped: 3, Time elapsed: 0.006 s -- in BehaviorTests.CallbackFutureTest
[INFO] Running BehaviorTests.TimeoutTest
[WARNING] Tests run: 4, Failures: 0, Errors: 0, Skipped: 2, Time elapsed: 0.013 s -- in BehaviorTests.TimeoutTest
[INFO] Running BehaviorTests.InterceptorTest
[INFO] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.026 s -- in BehaviorTests.InterceptorTest
[INFO] Running BehaviorTests.DownloadProgressTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in BehaviorTests.DownloadProgressTest
[INFO] Running BehaviorTests.Http2Test
[WARNING] Tests run: 5, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.007 s -- in BehaviorTests.Http2Test
[INFO] 
[INFO] Results:
[INFO] 
[WARNING] Tests run: 418, Failures: 0, Errors: 0, Skipped: 41
[INFO] 
[INFO] 
[INFO] --- jar:3.1.0:jar (default-jar) @ unirest-bdd-tests ---
[WARNING] JAR will be empty - no content was marked for inclusion!
[INFO] 
[INFO] >>> source:3.3.1:jar (attach-sources) > generate-sources @ unirest-bdd-tests >>>
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-bdd-tests ---
[INFO] Updating license headers...
[WARNING] Unknown file extension: /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/src/test/resources/spidey.pdf
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-bdd-tests ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/target/jacoco.exec
[INFO] 
[INFO] <<< source:3.3.1:jar (attach-sources) < generate-sources @ unirest-bdd-tests <<<
[INFO] 
[INFO] 
[INFO] --- source:3.3.1:jar (attach-sources) @ unirest-bdd-tests ---
[INFO] No sources in project. Archive not created.
[INFO] 
[INFO] --- javadoc:3.8.0:jar (attach-javadocs) @ unirest-bdd-tests ---
[INFO] 
[INFO] --- jacoco:0.8.12:report (default-report) @ unirest-bdd-tests ---
[INFO] Skipping JaCoCo execution due to missing execution data file.
[INFO] 
[INFO] --- jacoco:0.8.12:check (default-check) @ unirest-bdd-tests ---
[INFO] Skipping JaCoCo execution due to missing execution data file:/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/target/jacoco.exec
[INFO] 
[INFO] --- install:3.1.2:install (default-install) @ unirest-bdd-tests ---
[INFO] Installing /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/pom.xml to /Users/chikodilichukwu/.m2/repository/com/konghq/unirest-bdd-tests/4.8.2-SNAPSHOT/unirest-bdd-tests-4.8.2-SNAPSHOT.pom
[INFO] Installing /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-bdd-tests/target/unirest-bdd-tests-4.8.2-SNAPSHOT.jar to /Users/chikodilichukwu/.m2/repository/com/konghq/unirest-bdd-tests/4.8.2-SNAPSHOT/unirest-bdd-tests-4.8.2-SNAPSHOT.jar
[INFO] 
[INFO] --------------------< com.konghq:unirest-java-bom >---------------------
[INFO] Building unirest-java-bom 4.8.2-SNAPSHOT                           [8/8]
[INFO]   from unirest-java-bom/pom.xml
[INFO] --------------------------------[ pom ]---------------------------------
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-java-bom ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-java-bom ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-java-bom/target/jacoco.exec
[INFO] 
[INFO] --- checkstyle:3.6.0:checkstyle (auto-checkstyle) @ unirest-java-bom ---
[INFO] Skipping org.apache.maven.plugins:maven-checkstyle-plugin:3.6.0:checkstyle report goal
[INFO] 
[INFO] --- checkstyle:3.6.0:check (auto-checkstyle) @ unirest-java-bom ---
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] >>> source:3.3.1:jar (attach-sources) > generate-sources @ unirest-java-bom >>>
[INFO] 
[INFO] --- license:1.8.0:format (default) @ unirest-java-bom ---
[INFO] Updating license headers...
[INFO] 
[INFO] --- jacoco:0.8.12:prepare-agent (default-prepare-agent) @ unirest-java-bom ---
[INFO] argLine set to -javaagent:/Users/chikodilichukwu/.m2/repository/org/jacoco/org.jacoco.agent/0.8.12/org.jacoco.agent-0.8.12-runtime.jar=destfile=/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-java-bom/target/jacoco.exec
[INFO] 
[INFO] <<< source:3.3.1:jar (attach-sources) < generate-sources @ unirest-java-bom <<<
[INFO] 
[INFO] 
[INFO] --- source:3.3.1:jar (attach-sources) @ unirest-java-bom ---
[INFO] 
[INFO] --- javadoc:3.8.0:jar (attach-javadocs) @ unirest-java-bom ---
[INFO] Not executing Javadoc as the project is not a Java classpath-capable package
[INFO] 
[INFO] --- jacoco:0.8.12:report (default-report) @ unirest-java-bom ---
[INFO] Skipping JaCoCo execution due to missing execution data file.
[INFO] 
[INFO] --- jacoco:0.8.12:check (default-check) @ unirest-java-bom ---
[INFO] Skipping JaCoCo execution due to missing execution data file:/Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-java-bom/target/jacoco.exec
[INFO] 
[INFO] --- install:3.1.2:install (default-install) @ unirest-java-bom ---
[INFO] Installing /Users/chikodilichukwu/Documents/GitHub/unirest-java/unirest-java-bom/pom.xml to /Users/chikodilichukwu/.m2/repository/com/konghq/unirest-java-bom/4.8.2-SNAPSHOT/unirest-java-bom-4.8.2-SNAPSHOT.pom
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Summary for unirest 4.8.2-SNAPSHOT:
[INFO] 
[INFO] unirest ............................................ SUCCESS [  0.819 s]
[INFO] unirest-java-core .................................. SUCCESS [  1.819 s]
[INFO] unirest-modules-gson ............................... SUCCESS [  0.541 s]
[INFO] unirest-modules-jackson ............................ SUCCESS [  0.580 s]
[INFO] unirest-modules-jackson-legacy ..................... SUCCESS [  0.570 s]
[INFO] unirest-modules-mocks .............................. SUCCESS [  1.177 s]
[INFO] unirest-bdd-tests .................................. SUCCESS [  6.051 s]
[INFO] unirest-java-bom ................................... SUCCESS [  0.024 s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  11.704 s
[INFO] Finished at: 2026-04-30T17:10:02-04:00
[INFO] ------------------------------------------------------------------------




clean: Deletes old build output, usually the target folder.

compile: Compiles the source code.

package : Builds the project package, like a .jar.

verify: Runs checks/tests to verify the project is valid.

install: Installs the built artifact into your local Maven repository.

Maven installs the built project artifact into my local Maven repository.