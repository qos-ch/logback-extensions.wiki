The Logback JSON extension allows log messages to be formatted as [JSON](http://www.json.org).  It must be paired with another extension that enables your desired JSON Processor (see below).

This extension is organized as 2 modules:

- `logback-ext-json-core`: Provides base classes needed for handling any type of logging event.
- `logback-ext-json-classic`: Provides classes for formatting standard Logback [ILoggingEvent](http://logback.qos.ch/apidocs/ch/qos/logback/classic/spi/ILoggingEvent.html) events.

A 3rd module for handling Logback [access events](http://logback.qos.ch/access.html) does not currently exist, but can be added by the community.

## JSON Processor

The above JSON modules provide only general Logback JSON support.  They cannot function alone - they must be paired with a JSON Processor of your choice, based on your application's runtime requirements.

The `logback-ext-jackson` module is currently the only out-of-the-box JSON Processor module, which uses the [Jackson](http://jackson.codehaus.org) JSON Processor - a very common processor in Java applications.  Additional JSON processor module implementations can be added by the community as necessary.

## Usage

1. Add the following .jars to your application's classpath:
<table>
  <tr>
    <th>Jar</th>
    <th>Maven or Ant+Ivy</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td><code>logback-ext-json-core-<em>version</em>.jar</code></td>
    <td></td>
    <td>Not necessary.  Pulled automatically by other dependencies below.</td>
  </tr>
  <tr>
    <td><code>logback-ext-json-classic-<em>version</em>.jar</code></td>
    <td><pre>
&lt;dependency&gt;
    &nbsp;&nbsp;&nbsp;&nbsp;&lt;groupId&gt;ch.qos.logback.extensions&lt;/groupId&gt;
    &nbsp;&nbsp;&nbsp;&nbsp;&lt;artifactId&gt;logback-ext-json-classic&lt;/artifactId&gt;
    &nbsp;&nbsp;&nbsp;&nbsp;&lt;version&gt;<em>version</em>&lt;/version&gt;
    &nbsp;&nbsp;&nbsp;&nbsp;&lt;scope&gt;runtime&lt;/scope&gt;
&lt;/dependency&gt;
</pre></td>
    <td></td>
  </tr>
  <tr>
    <td><code>logback-ext-jackson-<em>version</em>.jar</code></td>
    <td><pre>
&lt;dependency&gt;
    &nbsp;&nbsp;&nbsp;&nbsp;&lt;groupId&gt;ch.qos.logback.extensions&lt;/groupId&gt;
    &nbsp;&nbsp;&nbsp;&nbsp;&lt;artifactId&gt;logback-ext-jackson&lt;/artifactId&gt;
    &nbsp;&nbsp;&nbsp;&nbsp;&lt;version&gt;<em>version</em>&lt;/version&gt;
    &nbsp;&nbsp;&nbsp;&nbsp;&lt;scope>runtime&lt;/scope&gt;
&lt;/dependency&gt;
</pre></td>
  <td></td>
  </tr>
  <tr>
    <td>A Jackson implementation .jar of your choice</td>
    <td><pre>
&lt;dependency&gt;
    &nbsp;&nbsp;&nbsp;&nbsp;&lt;groupId&gt;org.codehaus.jackson&lt;/groupId&gt;
    &nbsp;&nbsp;&nbsp;&nbsp;&lt;artifactId&gt;jackson-mapper-asl&lt;/artifactId&gt;
    &nbsp;&nbsp;&nbsp;&nbsp;&lt;version&gt;<em>Jackson Version</em>&lt;/version&gt;
    &nbsp;&nbsp;&nbsp;&nbsp;&lt;scope>runtime&lt;/scope&gt;
&lt;/dependency&gt;
</pre></td>
    <td>Logback Extensions compiles against Jackson 1.9.5 or later, but should work with most earlier Jackson versions.</td>
  </tr>
</table>
2. Configure `logback.xml`
Example TBD