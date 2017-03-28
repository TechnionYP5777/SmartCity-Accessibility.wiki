## Logging framework - Logback

Logback is our actual logger.  We configure it to store and display our logs in any way that fits us, for example we can print the logs to the console, output the to a file or even send them to an sql db.

For our configuration we decided to print it to console and to store it in a log file.
The configuration can be found under `src/main/resources/logback.xml` and it is set as follows :
```
<configuration>
    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${user.dir}/logs/logFile.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <!-- daily rollover -->
            <fileNamePattern>${user.dir}/logs/logFile.%d{yyyy-MM-dd}.log</fileNamePattern>

            <!-- keep 1 days' worth of history -->
            <maxHistory>5</maxHistory>
        </rollingPolicy>

        <encoder>
            <pattern>%d{HH:mm:ss.SSS}  %-4relative [%thread] %-5level %logger{35} - %msg%n</pattern>
        </encoder>
    </appender>

    <root level="info" additivity="false">
        <appender-ref ref="STDOUT"/>
        <appender-ref ref="FILE"/>
    </root>
</configuration>
```

The two appenders are console and file appenders.  Each log message includes a timer to when the message was written, the log level (info, debug, etc..) and a few more minor details.

## Logging facade - SLF4j

A logging facade allows us to use a standard logging api regardless of the actual logger we user (in our case logback).
This allows us to change the actual logger used with ease if we so choose, in addition to providing a very intuitive api for the logger.

The logger is used by importing 
```
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
```
and initializing as such :
```
private static Logger logger = LoggerFactory.getLogger( MyClass.class );
```

Now we can use the logger anywhere in the class with messages in the form of `logger.info("my message")`. 
Every message is sent to all the appenders we have defined in the logback conf file.