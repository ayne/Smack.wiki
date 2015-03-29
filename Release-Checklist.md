Check that
- there are no `-SNAPSHOT` dependencies
- there are no `-alpha`/`-beta` dependencies

Then 

1. Copy the Changelog from Bamboo into `resources/releasedocs/changelog.html`
2. set the version in `version.gradle`
3. Create the commit: `git ca -m "Smack <version>"`
4. create a *signed* tag: `git tag -s <version>`

Then 

clean the directory (`git clean -x -d -f`)

Release with

`gradle eclipse uploadArchives distributionZip`

Then 

- Push branches and release tag
- Stage and deploy on `oss.sonatype.org`
- Upload to Ignite Realtime website
- Post release announcement