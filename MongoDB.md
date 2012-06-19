The Logback MongoDB extension enables Logback to post messages to [MongoDB](http://www.mongodb.org/), a scalable, high-performance, open source NoSQL database.

## Usage (Tomcat)

To use logback-access with Tomcat and MongoDB,
place the files _logback-core-1.0.6.jar_, _logback-access-1.0.6.jar_, _logback-ext-mongodb-core-0.1.0.jar_, _logback-ext-mongodb-access-0.1.0.jar_ and _mongo-java-driver-2.7.3.jar_ under _$TOMCAT_HOME/lib/_ directory,
where _$TOMCAT_HOME_ is the folder where you have installed Tomcat.
Please see also original [logback-access configuration instructions](http://logback.qos.ch/access.html#configuration).

To configure Tomcat in order to use LogbackValve, add the following lines to the Tomcat server configuration file,
namely _$TOMCAT_HOME/conf/server.xml_:

<pre>
&lt;Valve className="ch.qos.logback.access.tomcat.LogbackValve"/>
</pre>

and create a new file, namely _$TOMCAT_HOME/conf/logback-access.xml_ with following content

<pre>
&lt;configuration>
  &lt;appender name="MONGO" class="ch.qos.logback.ext.mongodb.MongoDBAccessEventAppender">
     &lt;uri>mongodb://test:test@localhost/local.logs&lt;/uri>
  &lt;/appender>
  &lt;appender-ref ref="MONGO" />
&lt;/configuration>
</pre>

Start MongoDB daemon

<pre>
mongod --dbpath /database/location
</pre>

[add the user](http://www.mongodb.org/display/DOCS/Security+and+Authentication) 
_test_ with password _test_ to MongoDB database _local_ and restart MongoDB daemon

<pre>
mongod --auth --dbpath /database/location
</pre>

with authentication enabled.

Start Tomcat and access via Browser a deployed web application. Your
access logs are available in MongoDB:

<pre>
mongo localhost/local -u test -p test
db.logs.count()
db.logs.find( {"response.statusCode": 200 } )
</pre>

The structure of access logs looks like

![Screenshot Logback Access Event](img/screenshot_mongodb_accessevent.jpg)