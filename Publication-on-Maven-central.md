In order to use this library easily, we need to deploy it to a remote repository. In order to allow for this, a project must have their artifacts deployed to the Central Repository.

# Fist publication
follow this [official guide](http://central.sonatype.org/pages/ossrh-guide.html)

# Upload new version
**NB**: Only releases can be uploaded to the central repository, that means files that won't change and that only depend on other files already released and available in the repository.
 
## requirements 
Sonatype Account.

Secret key file `secring.gpg`.

the gradle.properties with 
```
