What I learned

Advanced Maven Lab

Part 1: Checkstyle via Maven
- Found the Checkstyle plugin in the pom.xml.
- It was configured in <build><plugins>.
- The config file was in src/main/resources/checkstyle-config-studio.xml.
- Ran mvn checkstyle:checkstyle and mvn checkstyle:check.
- Tested checkstyle.failOnViolation as true and false.

Part 2: Maven Site
- Found the reporting section in pom.xml.
- Ran mvn site:site.
- Opened target/site/index.html.
- Reviewed the generated reports.

Part 3: Existing Maven Project
- Cloned unirest-java.
- Imported it into IntelliJ as a Maven project.
- Ran clean, compile, package, verify, and install.
- Confirmed that install adds the artifact to the local Maven repository.