The Logback Extensions project is built with [Maven](http://maven.apache.org), version 2.2.1 or later (3.x works fine).  After ensuring maven is installed and working properly, you build via the following command in the root of the project directory:

    mvn install

## Deploying Artifacts

`mvn install` will build and store the built `.jar` files on your local disk only.  To be available to others, they must be uploaded to a publicly accessible repository.

### Your Own Repository

If you would like to build and deploy Logback Extensions to your own public repository, you may do the following:

1. Open your `$HOME/.m2/settings.xml` file for editing.  See the [Maven Settings Reference](http://maven.apache.org/settings.html) if you don't know what this file is or don't yet have one.
2. Add a new `profile` to the `profiles` section:
    <pre>
    &lt;profiles&gt;
        ...
        &lt;profile&gt;
            &lt;id&gt;logback-extensions&lt;/id&gt;
            &lt;properties&gt;
                &lt;logback-extensions.repository.releases.url&gt;<b>YOUR_RELEASE_URL_HERE</b>&lt;/logback-extensions.repository.releases.url&gt;
                &lt;logback-extensions.repository.snapshots.url&gt;<b>YOUR_SNAPSHOT_URL_HERE</b>&lt;/logback-extensions.repository.snapshots.url&gt;
            &lt;/properties&gt;
        &lt;/profile&gt;
    &lt;/profiles&gt;
    </pre>
3. Ensure this new profile is in your `activeProfiles` section:
    <pre>
    &lt;activeProfiles&gt;
        ...
        &lt;activeProfile&gt;logback-extensions&lt;/activeProfile&gt;
    &lt;/activeProfiles&gt;
    </pre>
4. Add two new `server` entries to the `servers` section:
    <pre>
    &lt;servers&gt;
        ...
        &lt;server&gt;
            &lt;id&gt;logback-extensions.repository.releases&lt;/id&gt;
            &lt;username&gt;YOUR_USERNAME_FOR_THE_ABOVE_RELEASES_URL&lt;/username&gt;
            &lt;password&gt;YOUR_PASSWORD_FOR_THE_ABOVE_RELEASES_URL&lt;/password&gt;
        &lt;/server&gt;
        &lt;server&gt;
            &lt;id&gt;logback-extensions.repository.snapshots&lt;/id&gt;
            &lt;username&gt;YOUR_USERNAME_FOR_THE_ABOVE_SNAPSHOTS_URL&lt;/username&gt;
            &lt;password&gt;YOUR_PASSWORD_FOR_THE_ABOVE_SNAPSHOTS_URL&lt;/password&gt;
        &lt;/server&gt;
    &lt;/servers&gt;
    </pre>
5. Save and exit the file.

Now when you run `mvn deploy -Prelease` at the root of the project, the build will deploy the artifacts to the repositories you specified.