This page describes the steps required to publish a new final release of Juiser.

Juiser is released to the Central Repository according to the [Central Repository Apache Maven Guide](http://central.sonatype.org/pages/apache-maven.html).

## Summary

This summary is for those that have already run a release at least once before.  If you haven't, read and follow the **Release Process** documentation below.

    ```bash
    git checkout <release-branch>
    # ensure git status reports no changes:
    git status
    # assuming no reported changes:
    mvn clean
    mvn release:clean
    # assuming no build errors:
    mvn release:prepare
    # assuming no errors/warnings:
    mvn release:perform
    ```

## Release Process

### Prerequisites
- JDK 8 is installed, `$JAVA_HOME` is set, and `$JAVA_HOME/bin` is added to your `$PATH`
- Git 2.9+ is installed (e.g. `brew install git`) 
- Maven **3.3.9+** is installed and `mvn` is available in your `$PATH`
- The `gpg2` encryption client is installed and in your path (e.g. `brew install gpg2`).
- You have [both created and distributed your GPG keys](http://central.sonatype.org/pages/working-with-pgp-signatures.html) (note that if you used `brew install gpg2` as recommended, the executable for these commands is `gpg2` and _not_ `gpg`).
- You have [created a Sonatype OSS issues account](https://issues.sonatype.org/secure/Signup!default.jspa)
- You have [created an issue](https://issues.sonatype.org/projects/OSSRH) requesting deploy permissions for Juiser and that account has been granted release permissions to the Sonatype OSS repository for org.juiser. 
  - The `Project` for the Jira issue you create on Sonatype is `Community Support - Open Source Project Repository Hosting (OSSRH)`.
  - The `Issue Type` should be set to `New Project`
  - For the `Summary` field, enter: `requesting deploy rights for org.juiser groupId`
  - The `Group Id` field should be set to `org.juiser`
  - The `Project URL` and `SCM url` fields should both be set to `https://github.com/juiser/juiser`
  - The `username` field should be username you created for your sonatype account
  - To speed things up you could also send an email to Les requesting him to authorize the petition in the issue. Make sure you include the link to the Sonatype Jira issue you created.
  - Note: It can take a day or two for your request to be approved.

  - If you do not yet have permissions and you believe you should, [open a GitHub Issue and request it](https://github.com/juiser/juiser/issues) and we'll work with Sonatype to grant you those permissions if you should have them.

- You have configured `$HOME/.m2/settings.xml` and added the following profiles:
```xml
<servers>
...
    <server>
      <id>ossrh</id>
      <username>your https://issues.sonatype.org username</username>
      <password>your https://issues.sonatype.org password</password>
    </server>
...
</servers>
...
<profiles>
	...
	<profile>
	    <id>ossrh</id>
	    <properties>
	        <gpg.executable>gpg2</gpg.executable>
	        <gpg.keyname>YOUR_GPG_KEY_NAME</gpg.keyname>
	        <gpg.passphrase>YOUR_GPG_PASSPHRASE</gpg.passphrase>
	    </properties>
	</profile>
	...
</profiles>
```
where `YOUR_GPG_KEY_NAME` is the key name you gave the key when you created it and `YOUR_GPG_PASSPHRASE` is the passphrase you used when you created the key.

    NOTE: adding these lines is a security risk if your `$HOME/.m2/settings.xml` file is readable by anyone other than you! Ensure you've protected that file, e.g.
```bash
chmod go-rwx $HOME/.m2/settings.xml
```
    Again, the `gpg.executable` name of `gpg2` assumes you used `brew install gpg2`.

### Pre Release

1. Ensure all changes for the version being released have been represented in the project's top-level `changelog.md` file in a section named after the version, listing the changes associated with the release.  No release should be published without appropriate change log entries!

    The new section should be written in a feature branch and then those changes should be merged into the release branch right before you perform the release.

2. Ensure all changes that are to be released (including changelog edits) have been committed to the project's release branch and that the [Travis CI project status](https://travis-ci.org/juiser/juiser) representing those changes reports no errors whatsoever.

## Perform the Release

1. After the above prerequisites have been satisfied and you have performed the pre-release verification, run the following on the command line:
    
    ```bash
    git checkout <release-branch>
    # ensure git status reports no changes:
    git status
    # assuming no reported changes:
    mvn clean
    mvn release:clean
    # assuming no build errors:
    mvn release:prepare
    ```
    
    Enter the release version and the SCM release tag / label.  Usually the actual release number is fine, e.g. `0.8.0` or `1.3.8`.
    
    When asked for the next development version, Maven will assume and prompt for a point revision change, e.g. `0.8.2-SNAPSHOT` when current is `0.8.1-SNAPSHOT`.  Therefore **be sure to manually introduce the next minor version overlooking the suggested point one**.

    If in doubt, ask one of the project committers.
    
    Ok, continuing on.  

2. Assuming the previous build commands did not result in errors:
    ```bash
    mvn release:perform
    ```
    This will build the final versioned artifacts and release them to the Central Repository.  The sync time usually takes about 2 to 3 hours to make the artifacts available to the world.

### Post Release

Project Documentation update is now fully automated.

#### 1. GitHub Tasks

- Close the [milestone](https://github.com/juiser/juiser/milestones) that represents the just-released version.

- Add a new [milestone](https://github.com/juiser/juiser/milestones) that represents the next version to be released.  Newly created issues can then have easy access to a milestone.