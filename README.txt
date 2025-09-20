Flowfit Spring Boot scaffold
============================

What I generated:
- pom.xml (Maven project)
- src/main/java/com/flowfit/Application.java
- src/main/java/com/flowfit/config/DatabaseConfig.java
- src/main/java/com/flowfit/controllers/...  (controller stubs generated for each PHP file in controllers/)
- src/main/java/com/flowfit/models/...      (copied original models folder for reference)
- src/main/resources/application.properties (fill DB credentials)
- src/main/resources/static/...            (your original views copied here)

Important notes:
- Each generated controller is a stub that returns 501 Not Implemented and a message indicating
  which original PHP file to port. Open each controller and replace the TODO with translated Java logic.
- Controllers preserve the same request path as the original PHP filename (e.g., /login_controller.php).
- Static views were copied as-is into resources/static. If they contain PHP code (<?php ... ?>) that must
  be executed server-side, you will need to refactor those views into pure HTML or templates (Thymeleaf/JSP)
  and move server-side logic into the corresponding Java controllers.
- To build:
  1. Edit src/main/resources/application.properties and add your DB credentials/schema.
  2. From the project root (where pom.xml is), run:
     mvn package
  3. Run the jar:
     java -jar target/flowfit-springboot-0.0.1-SNAPSHOT.jar

- This is a scaffold to speed up migration. I generated one controller per PHP controller found so you can port the SQL and logic.
