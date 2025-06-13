1. First, we'll need to modify your service in the `docker-compose.yml` to expose a debug port and set the Java debug options.
```
  conluz:
    # ... existing configuration ...
    ports:
      - "8443:8443"
      - "5005:5005"  # Add debug port
    environment:
      # ... existing environment variables ...
      - JAVA_OPTS=-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005
```
2. Set up the debug configuration in IntelliJ IDEA [https://www.jetbrains.com/help/idea/2025.1/run-and-debug-a-spring-boot-application-using-docker-compose.html#debug_app](https://www.jetbrains.com/help/idea/2025.1/run-and-debug-a-spring-boot-application-using-docker-compose.html#debug_app):
    1. Go to `Run | Edit Configurations`
    2. Click the plus icon (`+`) and select "Remote JVM Debug"
    3. Give it a name (e.g., "Docker Debug")
    4. Keep the default port as 5005
    5. Apply the changes

3. Start your application:
    1. First, start your Docker Compose services normally: `docker-compose up`
    2. Once the services are running, start the debug session in IntelliJ IDEA by clicking the debug icon next to your Remote JVM Debug configuration

4. Set breakpoints in your code by clicking on the left gutter of the editor at the desired line numbers.
5. When you make requests to your application, IntelliJ IDEA will pause execution at your breakpoints, allowing you to:
    - Examine variable values
    - Step through code
    - Evaluate expressions
    - View the call stack

The debugger will connect to your application running in the Docker container, and you'll have full debugging capabilities (https://www.jetbrains.com/help/idea/2025.1/docker-tutorial-tomcat-debug.html#-40old5_46](https://www.jetbrains.com/help/idea/2025.1/docker-tutorial-tomcat-debug.html#-40old5_46).

Remember that the `suspend=n` option in the JAVA_OPTS means that your application will start running immediately without waiting for the debugger to connect. If you want the application to wait for the debugger before starting, you can change it to `suspend=y`.