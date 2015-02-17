Check that
- there are no `-SNAPSHOT` dependencies
- there are no `-alpha`/`-beta` dependencies
- create a *signed* tag
- clean the directory (`git clean -x -d -f`)
- set the version in `version.gradle`

Release with

`gradle uploadArchives distributionZip`

then 

- Stage and deploy on `oss.sonatype.org`
- Upload to Ignite Realtime website
- Post release announcement