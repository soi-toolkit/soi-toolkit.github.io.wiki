# Executing generator tests

Running all generator tests with the following command takes very long time and fails frequently due to some instability problem in some test. Not recommended unless you run a final check before release...

~~~
cd .../soi-toolkit-mule/tools/soitoolkit-generator/soitoolkit-generator
mvn test -PrunGeneratorTests
~~~

Instead it's better to run one significant test for each mule flow generator. To be able to test one Mule version at the time you can also specify what Mule version test:

~~~
cd .../soi-toolkit-mule/tools/soitoolkit-generator/soitoolkit-generator
mvn test -PrunGeneratorTests \
  -Dtest=RequestResponseServiceV2GeneratorTest#testOneWayServicesInOneCommonIC \
  -Dtest=OneWayServiceV2GeneratorTest#testOneWayServicesInOneCommonIC \
  -Dtest=OneWayServiceGeneratorTest#testOneWayServicesInOneCommonIC \
  -Dtest=OneWayRobustServiceGeneratorTest#testOneWayRobustServicesInOneCommonIC \
  -Dmule.version="3.4.0"
~~~

# Performing a release

For details see [soi-toolkit v1 Release Handling](https://code.google.com/p/soi-toolkit/wiki/DG_ReleaseHandling).

## Prepare

#### Switch to the `master` branch
    git checkout master

#### Merge develop to master
**TBD:** Using a release branch in between?

    git merge develop

#### Manually update the soi-toolkit version
To the release version, e.g. from `2.0.0-M4-SNAPSHOT` to `2.0.0-M4`, in the following files:
 * Constant `SOITOOLKIT_VERSION` in `tools/soitoolkit-generator/soitoolkit-generator/src/main/java/org/soitoolkit/tools/generator/model/impl/DefaultModelImpl.java`
 * `commons/poms/default-parent/pom.xml` --> `/ns:project/ns:properties/ns:soitoolkit.version`

#### Verify correct default Mule ESB version
Make sure that the default Mule version for the Maven-generator plugin is up tp date in:
 * `tools/soitoolkit-generator/soitoolkit-generator-maven-plugin/src/main/java/org/soitoolkit/tools/generator/maven/GenIntegrationComponentMojo.java` and `GenIntegrationComponentV2Mojo.java`

## Release IT
* `mvn clean test`
* `git commit -a -m "Commit for releasing v0.4.0"`
* `mvn release:clean release:prepare -DdryRun=true`
* `mvn release:clean release:prepare`
* `mvn release:perform`
* Go to Sonatypes staging repository and release it to synch with maven central repo
 * Go to: https://oss.sonatype.org
 * Login to the Nexus UI.
 * Go to Staging Repositories page.
 * Select a staging repository.
 * Select the soi-toolkit release
 * Click the Close button.
* Validate
 Perform the following steps:
 * Validate against the staging repo https://oss.sonatype.org/content/repositories/staging/org/soitoolkit/
 * Activate the maven profile soi-toolkit-sonatype in the maven `settings.xml` - file:

Code:

    <activeProfiles>
      <activeProfile>soi-toolkit-sonatype</activeProfile>
    </activeProfiles>

  * Remove org.soitoolkit from the local maven repository (to ensure that the artifacts are downloaded as expected from the Sonatypes staging repository)

  * If errors then you can after correcting the error either redeploy just one artefact or Click on the Drop button and redeploy all artefacts...

If something is wrong you can fix it on the release-tag in git and perform av redeploy to the staging repo from the tag-folder using:

    mvn release:clean
    git checkout soitoolkit-2.0.0-M4
    mvn deploy -Psonatype-oss-release
    ...
    mvn deploy -f commons/poms/mule-dependencies/mule-3.2.0-dependencies/pom.xml -Psonatype-oss-release
    ...
    git checkout master

**NOTE:** Don't forget to merge the relevant changes to developer as well...
* Deploy
 Perform the following steps:
 * Manually deploy the eclipse plugin as described below
 * Publish to central repo
 * If ok go back to the Sonatype staging repository web-app, https://oss.sonatype.org
 Select the soi-toolkit release again and click on the Release button.
 Artifacts should now be synched with central repo on a hourly bases...

## Prepare for development of the next release

#### Switch to the `develop` branch
    git checkout develop

#### Merge back master to develop 
**TBD:** Using a release branch in between and then delete it?

    git merge master

#### Manually update the soi-toolkit version
To the release version, e.g. from `2.0.0-M4` to `2.0.0-M5-SNAPSHOT`, in the following files:

 * Constant `SOITOOLKIT_VERSION` in `tools/soitoolkit-generator/soitoolkit-generator/src/main/java/org/soitoolkit/tools/generator/model/impl/DefaultModelImpl.java`
 * `commons/poms/default-parent/pom.xml` --> `/ns:project/ns:properties/ns:soitoolkit.version`

#### Build
    mvn clean install

#### Commit to develop
    git commit -a -m "Start work on version n.n.n"

#### Push master and develop branch + new tag to origin
    git push --tags origin develop:develop master:master 