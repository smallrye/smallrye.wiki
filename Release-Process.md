This wiki page is intended to document the Release Process of the SmallRye Projects.

## Github Actions

[Github Actions](https://github.com/features/actions) Github Actions are a Github feature, so they integrate directly with the Github Repo and provide a way to execute Workflows on Github Events.

### Release Process

Ideally the Release Process should follow these steps:

* A committer triggers a Release
* The Release needs approval for other committers
* The Release must pass the following checks:
  * The branch being released must have a passing build
  * A Milestone with the version being released must exist
  * The Milestone being released must have all Issues closed and Pull Requests merged
  * The Sonar Quality Gates must be passing
* Set the version to be released
* Tag the code being released
* Publish binaries to Maven Central
* Create the Release change log
* Publish the change log in a Github Release
* Leave the code ready for the next development iteration

#### Pull Request model

A Release Process via opening a Pull Request can be achieved. The trick is to keep a file in the repository with the project version that can be modified and committed. This will signal the Workflow that a release needs to be performed and which version should be used. The branch of the commit indicates which branch should be used for release.

The Pull Request allows you to implement and perform all the checks as part of the Pull Request status. The built-in features of review and approval allow for other committers to approve or veto the release.

The Pull Request Merge will actually trigger the build and it can even be done by reusing the scripts developed in SmallRye Mutiny.

**Implementation**

This requires some configuration and setup, but once done, it should be straightforward to publish the release.

**Requirements**

* Add branch protection rules in Settings for `master`
  * Set Require pull request reviews before merging (at least 1 reviewer)
  * Set Dismiss stale pull request approvals when new commits are pushed
  * Set Require review from Code Owners
  * Set Require status checks to pass before merging for the GH Actions (check the build checks)
  * Set Require branches to be up to date before merging
* Create a project metadata `.github/project.yml` file. This is used to read properties and expose them between steps. Check below for a possible format.
* Create a `CODEOWNERS` file. Set who should be code owner for the release file. This will be used to set reviewers and approvals. Usually, it will be the team responsible for the project: https://github.com/orgs/smallrye/teams.
* Create a PAT (Personal Access Token) and set it as secret in the repo. For instance, `RELEASE_TOKEN`. This is required because the default Token used in Github Actions doesn't have push access, so make sure to add a scope that can push to the repository and the Release action needs to push commits to the repository.
* Add the Github Workflow Files
  * https://github.com/smallrye/smallrye-config/blob/master/.github/workflows/build.yml
  * https://github.com/smallrye/smallrye-config/blob/master/.github/workflows/pre-release.yml
  * https://github.com/smallrye/smallrye-config/blob/master/.github/workflows/release.yml
* Add encrypted versions of `maven-settings.xml` and `smallrye-sign.asc`. These are used to push to Maven Central and sign the generated JAR's.
  * https://github.com/smallrye/smallrye-config/blob/master/.github/release/maven-settings.xml.gpg
  * https://github.com/smallrye/smallrye-config/blob/master/.github/release/smallrye-sign.asc.gpg

**maven-settings.xml sample file**

```xml
name: SmallRye Config
<settings>
  <servers>
    <server>
      <id>oss.sonatype</id>
      <username>CHANGE_ME</username>
      <password>CHANGE_ME</password>
    </server>
  </servers>
  <profiles>
    <profile>
      <id>ossrh</id>
      <activation>
        <activeByDefault>true</activeByDefault>
      </activation>
      <properties>
        <gpg.executable>gpg</gpg.executable>
        <gpg.passphrase>CHANGE_ME</gpg.passphrase>
        <gpg.keyname>CHANGE_ME</gpg.keyname>
      </properties>
    </profile>
  </profiles>
</settings>
```


* Add the secret to decrypt the files in the repo. Use the name `SECRET_PASSPHRASE`
* The project Parent POM may require changes to the Maven Release Plugin. Ideally, you want to set the following configuration:
  * autoVersionSubmodules = true
  * tagNameFormat = @{project.version}
  * preparationGoals = verify
  * pushChanges = false
  * localCheckout = true
  * remoteTagging = false
  * arguments = -DskipTests ${release.arguments}

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-release-plugin</artifactId>
    <version>${version.release.plugin}</version>
    <configuration>
        <autoVersionSubmodules>true</autoVersionSubmodules>
        <tagNameFormat>@{project.version}</tagNameFormat>
        <preparationGoals>verify</preparationGoals>
        <pushChanges>false</pushChanges>
        <localCheckout>true</localCheckout>
        <remoteTagging>false</remoteTagging>
        <arguments>-DskipTests ${release.arguments}</arguments>
    </configuration>
</plugin>
```

* You also need to set the Maven GPG Plugin to use the following configuration:
  * --pinentry-mode
  * loopback

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-gpg-plugin</artifactId>
    <version>1.6</version>
    <configuration>
        <gpgArguments>
            <arg>--pinentry-mode</arg>
            <arg>loopback</arg>
        </gpgArguments>
    </configuration>
</plugin>
```

* Remember to add the following secrets in the Github repo settings for the CI to work properly:
  * RELEASE_TOKEN (PAT to run the release commands)
  * SECRET_PASSPHRASE (Secret to decrypt Maven release files)
  * SONAR_TOKEN (Secret to push Sonar analysis to SonarCloud)
* **Push all changes to target Repo to activate the Workflows (don't use a Pull Request or it may trigger the Release Workflow)** This is because you also need to push the `project.yml` file and the release workflows monitor changes to this file. Alternative, push this file first and then the workflows.

**project.yml sample file**

```yml
name: SmallRye Config
release:
  current-version: 2.0.0
  next-version: 2.0.1-SNAPSHOT
```

This file can contain any metadata required by the project. For now, it is used to state the current and next version for release, but it can be used for other stuff. The [Project Metadata Action](https://github.com/radcortez/project-metadata-action) reads the file and expose all its properties as output parameters to use across Github Actions Workflows steps.

**Perform the Release**

* Just change the current-version and next-version properties stored in `.github/project.yml`, commit the file and open a Pull Request to the branch you want to release. 
* **The Pull Request needs to come from a branch in the origin repository.** Right now, by security reasons, secrets are not propagated to forks, even for Pull Requests opened to the original repository (https://github.community/t5/GitHub-Actions/Github-Workflow-not-running-from-pull-request-from-forked/m-p/33547/highlight/true#M1555)
* Immediately, a review request will be sent to the owners set in `CODEOWNERS`.
* A few checks are performed (Milestone exists, issues open). If everything passes, the Github Action bot will also review and approve your Pull Request. If not, it will Request Changes. It assumes that the Milestone title is exactly the same as the project version.
* If all checks pass and there is an Approved Review from any of the code owners, than you can Merge the Pull Request.
* The Pull Request Merge will trigger the actual release.
* It will read the release version and new development version from `.github/project,yml` and use Maven Release Plugin to update the project and perform the release (set release version, tag the code, set new development version, release the code, deploy to Maven Central).
* Closes the associated Milestone, generates Changelog from the Milestone issues and creates a Github Release.
* Feel free to delete the release branch.

**Resources**
* https://github.com/radcortez/smallrye-config-release/blob/master/.github/workflows/pre-release.yml
* https://github.com/radcortez/smallrye-config-release/blob/master/.github/workflows/release.yml
* https://github.com/radcortez/project-metadata-action
* https://github.com/radcortez/milestone-review-action
* https://github.com/radcortez/milestone-release-action


