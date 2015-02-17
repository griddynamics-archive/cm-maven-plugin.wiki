Lets assume [pom.xml](../blob/master/pom.xml) has version 3.**4**.0-SNAPSHOT.
So we're going to release version 3.4.0, the next development version will be
3.**5**.0-SNAPSHOT. Steps:

Check if all new files have a proper header with copyright notice and license.

Make the release in Git and Nexus ("new development version" should be entered
manually):

    mvn clean
    mvn release:prepare
    mvn release:perform

Update Maven Site documentation:

    git fetch origin
    git checkout cm-maven-plugin-3.4.0  # Use the newly released version
    mvn site
    git checkout gh-pages 
    cp -r target/site site/3.4.0        # Use the newly released version
    git add site/3.4.0
    git commit -m "Upload site documentation for 3.4.0 release"
    git push origin gh-pages
    git checkout master

After that Maven site documentation is available at
`http://griddynamics.github.io/cm-maven-plugin/site/3.4.0`.

Update root [README](../blob/master/README.md):
 * set Maven coordinates to the newly released version
 * update link to the Maven site on GitHub pages for the last release.