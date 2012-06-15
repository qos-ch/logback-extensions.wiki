The logback Eclipse extension enables Eclipse [RCP applications/plugins](http://www.vogella.com/articles/EclipsePlugIn/article.html) to use logback to display messages in [Eclipse's Error Log](http://help.eclipse.org/ganymede/index.jsp?topic=/org.eclipse.pde.doc.user/guide/tools/views/error_log.htm). 

<b><font color='red'>The documentation below is a placeholder for an upcoming Eclipse plugin (not yet available) that wraps the [`EclipseLogAppender`](https://github.com/qos-ch/logback-extensions/blob/master/eclipse/src/main/java/ch/qos/logback/ext/eclipse/EclipseLogAppender.java). The details regarding the plugin are subject to change. However, the `EclipseLogAppender` can still be included directly in your RCP projects. </font></b>

## Install

Currently, this plugin has only been tested on Eclipse Indigo (Version: Indigo Service Release 2, Build id: 20120216-1857). The plugin might have to be recompiled for earlier versions of Eclipse.

**Eclipse update site:** TBD

## Usage

<ol>
<li>Edit your RCP application's manifest (<code>${project.root}/META-INF/MANIFEST.MF</code>) to include the following property-values:

<table>
	<tr>
		<th>Property</th>
		<th>Value to add</th>
		<th>Purpose</th>
	</tr>
	<tr>
		<td><tt>Require-Bundle</tt></td>
		<td><tt>ch.qos.logback.ext.eclipse;bundle-version="${version}";resolution:=optional</tt> (where <code>${version}</code> is the actual version number of the logback extension for Eclipse)</td>
		<td>Adds support to log to Eclipse's Error Log via logback's <code>EclipseLogAppender</code>. It's optional so that if the bundle is removed, the SLF4J calls result in no operation.</td>
	</tr>
	<tr>
		<td><tt>Eclipse-RegisterBuddy</tt></td>
		<td><tt>ch.qos.logback.ext.eclipse</tt></td>
		<td>Eclipse requirement for classloading third-party libraries<a href="http://help.eclipse.org/indigo/index.jsp?topic=%2Forg.eclipse.platform.doc.isv%2Freference%2Fmisc%2Fbundle_manifest.html">(1)</a></td>
	</tr>
	<tr>
		<td><tt>Bundle-ClassPath</tt></td>
		<td><tt>/path/to/slf4j-api-1.6.6.jar</tt></td>
		<td>To compile SLF4J statements in RCP application</td>
	</tr>
</table>

 <b>Example:</b>

<pre>
Manifest-Version: 1.0
Bundle-ManifestVersion: 2
Bundle-Name: Helloworld
Bundle-SymbolicName: com.example.e4.helloworld; singleton:=true
Bundle-Version: 1.0.0.qualifier
Bundle-Activator: com.example.e4.helloworld.Activator
Bundle-Vendor: EXAMPLE
<b><font color='red'>Require-Bundle:  ch.qos.logback.ext.eclipse;bundle-version="1.0.0";resolution:=optional,</font></b>
 org.eclipse.ui,
 org.eclipse.core.runtime
Bundle-RequiredExecutionEnvironment: JavaSE-1.6
Bundle-ActivationPolicy: lazy
<b><font color='red'>Eclipse-RegisterBuddy: ch.qos.logback.ext.eclipse
Bundle-ClassPath: libs/slf4j-api-1.6.6.jar</font></b>,.
</pre>

</li>
<li>Edit your RCP application's build properties (<code>${project.root}/build.properties</code>) so that the binary output includes the SLF4J JAR and <code>logback.xml</code> (i.e., add the file paths to the <code>bin.includes</code> property).

  <b>Example:</b>
  
<pre>
source.. = src/
output.. = bin/
bin.includes = plugin.xml,\
               META-INF/,\
               icons/,\
               <b><font color='red'>src/logback.xml,\
               libs/slf4j-api-1.6.6.jar</font></b>

jars.compile.order = .
</pre>

</li>
<li>Define the <code>logback.xml</code> file (at the path specified in step 2) defining one or more <code>EclipseLogAppender</code> elements, each containing the symbolic name of an Eclipse plugin (must match the <code>Bundle-SymbolicName</code> property in the plugin's manifest) whose logger will write to the Error Log. For example:
<pre>
&lt;configuration>
	&lt;appender name="eclipse" class="ch.qos.logback.ext.EclipseLogAppender">
		&lt;bundleName>com.example.e4.helloworld&lt;/bundleName>
	&lt;/appender>
	&lt;root level="WARN">
		&lt;appender-ref ref="eclipse"/>
	&lt;/root>
&lt;/configuration>
</pre>
	The following log levels are mapped to Eclipse's status levels:
	
<table>
	<tr>
		<th><a href="http://logback.qos.ch/apidocs/ch/qos/logback/classic/Level.html">Logback Level</a></th>
		<th><a href="http://help.eclipse.org/indigo/index.jsp?topic=%2Forg.eclipse.platform.doc.isv%2Freference%2Fapi%2Forg%2Feclipse%2Fcore%2Fruntime%2FStatus.html">Eclipse Status</a></th>
	</tr>
	
	<tr><td>Level.TRACE</td><td>Status.CANCEL</td></tr>
	<tr><td>Level.ERROR</td><td>Status.ERROR</td></tr>
	<tr><td>Level.WARN</td><td>Status.WARN</td></tr>
	<tr><td>Level.INFO</td><td>Status.INFO</td></tr>
	<tr><td>Level.DEBUG (and all else)</td><td>Status.OK</td><tr>
</table>

</li>
</ol>

## Building from source

The JAR is built using Maven. This has been tested with Maven 2, but Maven 3 should also work.

1. From the logback-extensions root directory, enter:

        $ mvn package

	The JAR is built in:
	
		${logback-extensions.src}/eclipse/target/logback-ext-eclipse_1.0.0.jar
		
2. From Eclipse Indigo, import the RCP plugin project for this logback extension.

    a. Import the existing project by **File > Import > Existing projects into workspace**
    b. Clean and rebuild the project by **Project > Clean**.
    c. Export the project by **File > Export > Plugin**.
	
**TODO:** Use [pax-construct](http://www.ops4j.org/projects/pax/construct/maven-pax-plugin/plugin-info.html) or [tycho](http://wiki.eclipse.org/Tycho/Reference_Card) to build plugin from command-line.

## Creating Eclipse Update Site

TBD

## Sample Project
	
 1. Download the [sample Eclipse RCP plugin project]().
 2. From Eclipse, import the project into the workspace (menu **File > Import... > Existing projects into workspace**).
 3. Rebuild and run the project, which opens a new instance of Eclipse where the plugin is running.
 4. From the new Eclipse instance, choose menu **Sample Menu > Sample Command**, which creates a log entry (from logback) in the Error Log, as shown in the screenshot below.
	
![Screenshot of Eclipse's Error Log](img/screenshot_eclipse_errorlog.jpg)