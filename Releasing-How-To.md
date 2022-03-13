Prerequisites:
* You need to be added in the group "net.jadler" in the [Sonatype project](https://issues.sonatype.org/browse/OSSRH-5565) - see the [guide](https://central.sonatype.org/publish/manage-permissions/).
* You need push right in the git repository.

Release:
1. check that everything you want to release is pushed in the `master` branch: https://github.com/jadler-mocking/jadler/commits/master
1. decide the right version (use [semantic versioning scheme](https://semver.org/))
1. use `mvn release:prepare` to push release commits
1. use `mvn release:perform` to upload artefacts to Sonatype
    * In case there are some problems uploading to Sonatype, check [status page](https://status.maven.org/). If staging repository operations are timing out from cmdline, one can kill mvn task after it uploads artefacts to staging repo and then close and/or release it in [the web UI](https://oss.sonatype.org/#stagingRepositories).

1. close (and rename if necessary) [current milestone](https://github.com/jadler-mocking/jadler/milestones) (and create new one named "next")
1. create a [new release](https://github.com/jadler-mocking/jadler/releases)
1. wait for [Maven Central sync](https://repo1.maven.org/maven2/net/jadler/jadler-pom/)
