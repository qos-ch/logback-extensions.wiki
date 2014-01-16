The Logback Loggly extension enables Logback to post messages to [Loggly](http://www.loggly.com), a cloud logging service.

## Usage

Add the following .jar to your application's classpath:
<table>
  <tr>
    <th>Jar</th>
    <th>Maven or Ant+Ivy</th>
  </tr>
  <tr>
    <td><code>logback-ext-loggly-<em>version</em>.jar</code></td>
    <td><pre>
&lt;dependency&gt;
    &lt;groupId&gt;org.logback-extensions&lt;/groupId&gt;
    &lt;artifactId&gt;logback-ext-loggly&lt;/artifactId&gt;
    &lt;version&gt;<em>version</em>&lt;/version&gt;
    &lt;scope>runtime&lt;/scope&gt;
&lt;/dependency&gt;</pre></td>
  </tr>
</table>

### Pattern-formatted Messages

Simple `logback.xml` configuration:

    <configuration>
        <appender name="logglyAppender" class="ch.qos.logback.ext.loggly.LogglyAppender">
            <inputKey>YOUR_LOGGLY_INPUT_KEY_HERE</inputKey>
        </appender>
        ...
    </configuration>

By default the Loggly Appender uses a PatternLayout to control log event formatting.  The default pattern normalizes timestamps to UTC time, which is usually best for clustered environments that process requests from around the world.  The default pattern is:

    %d{"yyyy-MM-dd'T'HH:mm:ss.SSS'Z'",UTC} %-5level [%thread] %logger: %m%n

If this is not suitable, you can configure the pattern directly on the appender:

    <configuration>
        <appender name="logglyAppender" class="ch.qos.logback.ext.loggly.LogglyAppender">
            <inputKey>YOUR_LOGGLY_INPUT_KEY_HERE</inputKey>
            <pattern>%date %-5level [%thread] %logger{36} %m%n</pattern>
        </appender>
        ...
    </configuration>

### JSON Messages

Loggly enables some [powerful features](http://loggly.com/blog/2011/06/on-the-way-to-impressive/) when you send it JSON.  To enable JSON messages:

    <configuration>
        <appender name="logglyAppender" class="ch.qos.logback.ext.loggly.LogglyAppender">
            <inputKey>YOUR_LOGGLY_INPUT_KEY_HERE</inputKey>
            <layout class="ch.qos.logback.contrib.json.classic.JsonLayout">
                <jsonFormatter class="ch.qos.logback.contrib.jackson.JacksonJsonFormatter">
                    <!-- prettyPrint is probably ok in dev, but usually not ideal in production: -->
                    <prettyPrint>false</prettyPrint>
                </jsonFormatter>
            </layout>
        </appender>
        ...
    </configuration>

You will also need to add the following jars to your application's classpath:

<table>
  <tr>
    <th>Jar</th>
    <th>Maven or Ant+Ivy</th>
  </tr>
  <tr>
    <td><code>logback-json-classic-<em>version</em>.jar</code></td>
    <td><pre>
&lt;dependency&gt;
    &lt;groupId&gt;ch.qos.logback.contrib&lt;/groupId&gt;
    &lt;artifactId&gt;logback-json-classic&lt;/artifactId&gt;
    &lt;version&gt;<em>version</em>&lt;/version&gt;
    &lt;scope>runtime&lt;/scope&gt;
&lt;/dependency&gt;</pre></td>
  </tr>
  <tr>
    <td><code>logback-jackson-<em>version</em>.jar</code></td>
    <td><pre>
&lt;dependency&gt;
    &lt;groupId&gt;ch.qos.logback.contrib&lt;/groupId&gt;
    &lt;artifactId&gt;logback-jackson&lt;/artifactId&gt;
    &lt;version&gt;<em>version</em>&lt;/version&gt;
    &lt;scope>runtime&lt;/scope&gt;
&lt;/dependency&gt;</pre></td>
  </tr>
</table>

#### JsonFormatter

As you can see, we've chosen to use the [Jackson](https://github.com/qos-ch/logback-contrib/wiki/Jackson) JSON Processor (from `logback-contrib`) in the above example.  You may provide your own JsonFormatter implementation if you do not want to use Jackson.  A `JsonFormatter` _must_ be specified to direct which processor should be used at runtime since the JDK does not provide one by default.

#### Timestamp Formatting

By default the `JsonLayout` will **_NOT_** format the log event's timestamp.  It will just print the timestamp as a `long` (milliseconds since epoch). If you want a nicely formatted timestamp string, you can specify the timestamp format (as understood by [SimpleDateFormat](http://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html)) and time zone ID (as understood by the JDK [TimeZone](http://docs.oracle.com/javase/7/docs/api/java/util/TimeZone.html) class).  If a timestamp format is specified, but a time zone ID is not specified, the system default time zone will be assumed.  

Example config normalizing timestamps to UTC time:

    <configuration>
        <appender name="logglyAppender" class="ch.qos.logback.ext.loggly.LogglyAppender">
            <inputKey>YOUR_LOGGLY_INPUT_KEY_HERE</inputKey>
            <layout class="ch.qos.logback.contrib.json.classic.JsonLayout">
                <jsonFormatter class="ch.qos.logback.contrib.jackson.JacksonJsonFormatter">
                    <!-- prettyPrint is probably ok in dev, but usually not ideal in production: -->
                    <prettyPrint>false</prettyPrint>
                </jsonFormatter>
                <timestampFormat>yyyy-MM-dd'T'HH:mm:ss.SSS'Z'</timestampFormat>
                <timestampFormatTimezoneId>UTC</timestampFormatTimezoneId>
            </layout>
        </appender>
        ...
    </configuration>