# Logging

Open Integration Engine features quite robust levers for configuring logs it emits to your liking. OIE uses
[Log4j2](https://logging.apache.org/log4j/2.x/index.html) at its core to achieve this.

## Server-side logging

Server logs are configured with the `conf/log4j2.properties` file. The default configuration can be seen in
[GitHub](https://github.com/OpenIntegrationEngine/engine/blob/main/server/conf/log4j2.properties).

Fortunately this is quite standard Log4j2 file, so
we'll not go to deep with this here. Available configuration options can be found on
[the project's homepage](https://logging.apache.org/log4j/2.x/manual/configuration.html)

## Client-side logging

Client-side logs are also produced using Log4j2. The default configuration file can be seen
[here](https://github.com/OpenIntegrationEngine/engine/blob/main/client/src/log4j2.properties).

However, customization is a little different from the server side. Although Log4j2 is present on classpath, there are
no immediate and easily accessible ways to edit the `lo4j2.properties` file. The next most reasonable way to edit
the configuration is to simply override it.

Place a new file somewhere in your system and edit the contents to your liking. For example to get more logs out of the
TLS Manager plugin, you would have to add the following snippet to the file:

```properties
# TLS Manager
logger.tls-manager-plugin.name = org.openintegrationengine.tlsmanager
logger.tls-manager-plugin.level = INFO
```

The complete file would look something like this:

```properties
# sample properties to initialise log4j
rootLogger=ERROR, stdout

# stdout appender
appender.console.type=Console
appender.console.name=stdout
appender.console.layout.type=PatternLayout
appender.console.layout.pattern=%-5p %d %c: %m%n

# shut things up
logger.hl7v2.name=ca.uhn.hl7v2
logger.hl7v2.level=WARN

# TLS Manager
logger.tls-manager-plugin.name = org.openintegrationengine.tlsmanager
logger.tls-manager-plugin.level = INFO
```

Now, to apply this configuration, simply add a system property of
`-Dlog4j2.configurationFile=/absolute/path/to/log4j2.properties` to the client launcher of choice.
[Ballista](https://github.com/kayyagari/ballista) supports this via the `Java Configuration` field.
