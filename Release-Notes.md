## Version 0.3 (15.05.15)
### Major Changes and Enhancements
#### Logger Configuration
Configuration and activation of a specific LoggerFactory has changed since version 0.2; the factory to be used now has to be assigned explicitly:
```scala
import slogging._

// set logger fctory to be used
LoggerConfig.factory = PrintLoggerFactory()

// set log level
LoggerConfig.level = LogLevel.TRACE
```

#### New Backends
This release comes with the following new backends:
* `SLF4JLoggerFactory`: a wrapper around the slf4j logging library
* `WinstonLoggerFactory`: a wrapper around the Node.js winston logging library
* `HttpLoggerFactory`: a simple backend that sends log messages to a HTTP server via Ajavax POST requests

#### Disable Logging at Compile Time
It is now possible to disable logging altogether at compile time. To this end add
```scala
scalacOptions += "-Xmacro-settings:slogging.disable"
```
to your `build.sbt`.