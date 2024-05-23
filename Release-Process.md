This wiki page is intended to document the Release Process of the SmallRye Projects.

## Github Actions

[Github Actions](https://github.com/features/actions) Github Actions are a Github feature, so they integrate directly with the Github Repo and provide a way to execute Workflows on Github Events.

### Release Process

Ideally, the Release Process should follow these steps:

* A committer triggers a Release
* The Release needs approval from other committers
* The Release must pass the following checks:
  * The branch being released must have a passing build
  * A Milestone with the version being released must exist
  * The Milestone being released must have all Issues closed, and Pull Requests merged
  * The Sonar Quality Gates must be passing
* Set the version to be released
* Tag the code being released
* Publish binaries to Maven Central
* Create the Release change log
* Publish the change log in a GitHub Release
* Leave the code ready for the subsequent development iteration

#### Pull Request model

Opening a Pull Request can start a release process. The trick is to keep a file in the repository with the project version that can be modified and committed. This will signal the Release Process Workflow that a release needs to be performed and which version should be used. The branch of the commit indicates which branch must be used for the release.

The Pull Request allows you to implement and perform all the checks as part of the Pull Request status. The built-in review and approval features allow other committers to approve or veto the release.

**Implementation**

This requires some configuration and setup, but publishing the release once done should be straightforward.

**Requirements**

* Add branch protection rules in Settings for `main`
  * Set `Require a pull request before merging`
  * Set `Require approvals` (at least one reviewer)
  * Set `Dismiss stale pull request approvals when new commits are pushed`
  * Set `Require review from Code Owners`
  * Set `Require status checks to pass before merging` (add the property status checks)
  * Set `Require branches to be up to date before merging
* Create a project metadata file `.github/project.yml`. This is used to read properties and expose them between steps.

```yml
name: SmallRye Config
release:
  current-version: 2.0.0
  next-version: 2.0.1-SNAPSHOT
```

This file can contain any metadata required by the project. It is used to state the current and next version for release, but it can be used for other stuff. The [Project Metadata Action](https://github.com/radcortez/project-metadata-action) reads the file and exposes all its properties as output parameters to use across Github Actions Workflows steps.

* Create a `CODEOWNERS` file. Set the code owner for the release file. This will be used to set reviewers and approvals. Usually, the team responsible for the project is https://github.com/orgs/smallrye/teams.

* Add the GitHub Workflow Files (adjust as required)
  * https://github.com/smallrye/smallrye-config/blob/main/.github/workflows/pre-release.yml
  * https://github.com/smallrye/smallrye-config/blob/main/.github/workflows/release.yml

* **Push all the changes to the target Repo to activate the Workflows (don't use a Pull Request, or it may trigger the Release Workflow)** This is because you also need to push the `project.yml` file and the release workflows monitor changes to this file. Alternatively, push this file first and then the workflows.

* The required credentials for Nexus Sonatype repository and Signing keys are already available as GitHub Organization secrets:
  * MAVEN_DEPLOY_USERNAME
  * MAVEN_DEPLOY_TOKEN
  * MAVEN_GPG_PRIVATE_KEY
  * MAVEN_GPG_PASSPHRASE
  * RELEASE_TOKEN
  * SONAR_TOKEN

These are configured and used by the [GitHub Java Setup Action](https://github.com/actions/setup-java).

**Perform the Release**

* Change the `current-version` and `next-version` properties stored in `.github/project.yml`, commit the file, and open a Pull Request to the branch you want to release. 
* **The Pull Request must come from a branch in the origin repository.** Right now, for security reasons, secrets are not propagated to forks, even for Pull Requests targeting the original repository (https://github.community/t5/GitHub-Actions/Github-Workflow-not-running-from-pull-request-from-forked/m-p/33547/highlight/true#M1555)
* A review request will be sent to the owners set in `CODEOWNERS` immediately.
* A few checks are performed (Milestone exists, issues open). The Github Action bot will review and approve your Pull Request if everything passes. If not, it will Request Changes. The Milestone title must be the same name as the project version.
* If all checks pass and there is an Approved Review from any code owners, then you can Merge the Pull Request.
* The Pull Request Merge will trigger the actual release.
* It will read the release version and new development version from `.github/project.yml` and use the Maven Release Plugin to update the project and perform the release (set release version, tag the code, set new development version, release the code, deploy to Maven Central).
* Closes the associated Milestone, generates Changelog from the Milestone issues, and creates a GitHub Release.
* Feel free to delete the release branch.

**Resources**
* https://github.com/smallrye/smallrye-config/blob/main/.github/workflows/pre-release.yml
* https://github.com/smallrye/smallrye-config/blob/main/.github/workflows/release.yml
* https://github.com/radcortez/project-metadata-action
* https://github.com/radcortez/milestone-review-action
* https://github.com/radcortez/milestone-release-action
