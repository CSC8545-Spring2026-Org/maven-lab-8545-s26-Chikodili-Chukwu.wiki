EVENT is a specific activity. A JOB is a set of steps that run on the same runner. RUNNERS execute jobs. STEPS are actions and commands executed. GitHub Actions uses YAML files to define workflows.

on: push - runs workflow when code is pushed
setup-java  installs Java 25
cache: maven  - speeds up builds by caching dependencies
mvn -B package - compiles and packages the project
<img width="1268" height="751" alt="Screenshot 2026-04-14 at 1 06 56 AM" src="https://github.com/user-attachments/assets/d8a56753-1f9f-4ac8-b99f-75dd881c53ba" />


I used Cron syntax to schedule it to run every 5 minutes, but I disabled it after it was tested.
<img width="1310" height="795" alt="Screenshot 2026-04-13 at 11 58 25 PM" src="https://github.com/user-attachments/assets/4f848feb-aae7-488b-ab98-c7b97ea5267f" />


I chose CHOICE A:
I made a pull Trigger and a container.
- Pull Request verified code before merge, I ran into some errors actually which it pointed out and workflow ran automatically

 I used container: maven:3.9-eclipse-temurin-25 which provides an environment and removes need to setup Java

<img width="1486" height="783" alt="Screenshot 2026-04-14 at 12 59 32 AM" src="https://github.com/user-attachments/assets/43428227-d477-496c-8da7-d01979df48c0" />



