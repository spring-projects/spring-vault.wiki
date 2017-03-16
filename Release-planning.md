[Calendar](https://www.google.com/calendar/ical/pivotal.io_sq9g8olb883j075fug3runjttc%40group.calendar.google.com/public/basic.ics) - Probably most up to date.

# Releasing

* Update `repository` in `spring-vault-dependencies/pom.xml` to point to the appropriate repository

## Preparing a release from the Command line

Milestone:

```bash
mvn release:prepare -Pmilestone,spring -DreleaseProfiles=milestone,spring -DautoVersionSubmodules=true -DdevelopmentVersion=1.0.0.BUILD-SNAPSHOT -DreleaseVersion=1.0.0.RC1 -Dtag=1.0.0.RC1 -DpushChanges=false

git push --tags

mvn release:perform -Pmilestone,spring -DreleaseProfiles=milestone,spring

cd target/checkout

# Create docs
mvn install -Pdistribute 
```

Docs deployment:

* deploy docs file from spring-vault-distribution/target (spring-vault-(version)-docs.zip) to org/springframework/vault/spring-vault/(version number)
* Assign properties
   * `zip.name` = `spring-vault`
   * `zip.type` = `docs`
   * `zip.deployed` = `false`

