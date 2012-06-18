The Logback MongoDB extension enables Logback to post messages to [MongoDB](http://www.mongodb.org/), a scalable, high-performance, open source NoSQL database.

## Usage (Tomcat)

To use logback-access with Tomcat, after downloading the logback distribution,
place the files logback-core-1.0.6.jar, logback-access-1.0.6.jar, logback-ext-mongodb-0.1.0.jar and
mongo-java-driver-2.7.3.jar under $TOMCAT_HOME/lib/ directory,
where $TOMCAT_HOME is the folder where you have installed Tomcat.
Please see also original [logback-access configuration instructions](http://logback.qos.ch/access.html#configuration).

To configure Tomcat in order to use LogbackValve, add the following lines to the tomcat server configuration file,
namely $TOMCAT_HOME/conf/server.xml:

<pre>
&lt;Valve className="ch.qos.logback.access.tomcat.LogbackValve"/>
</pre>