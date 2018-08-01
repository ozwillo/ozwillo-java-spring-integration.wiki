In order to easily use this library, we have deployed it in a remote repository. We use Maven Central for that.

# First publication
Follow this [official guide](http://central.sonatype.org/pages/ossrh-guide.html)

# Upload new version
**NB**: Only releases can be uploaded to the central repository, that means files that won't change and that only depend on other files already released and available in the repository.
 
## Requirements 
* Sonatype Account.

* Secret key file `secring.gpg`.

* The `gradle.properties` file
```
POM_NAME=Ozwillo java spring intergration
POM_ARTIFACT_ID=ozwillo-java-spring-integration
VERSION_NAME=
GROUP=com.ozwillo

POM_DESCRIPTION=Spring 4 Ozwillo client libraries
POM_URL=https://github.com/ozwillo/ozwillo-java-spring-integration
POM_SCM_URL=https://github.com/ozwillo/ozwillo-java-spring-integration
POM_SCM_CONNECTION=scm:hg:https://github.com/ozwillo/ozwillo-java-spring-integration
POM_SCM_DEV_CONNECTION=scm:hg:https://github.com/ozwillo/ozwillo-java-spring-integration
POM_LICENCE_NAME=GNU General Public License, Version 3.0
POM_LICENCE_URL=https://www.gnu.org/licenses/gpl-3.0
POM_DEVELOPER_ID=ozwilloadmin
POM_DEVELOPER_NAME=Admin Ozwillo

NEXUS_USERNAME=
NEXUS_PASSWORD=

signing.keyId=
signing.password=
signing.secretKeyRingFile=/{yourHomeRepertoire}/.gnupg/secring.gpg
```
## Upload
Run this command in the project root directory :
```
./gradlew -PPUBLISH uploadArchives
```
## Releasing the Deployment
[Detailed steps](http://central.sonatype.org/pages/releasing-the-deployment.html)