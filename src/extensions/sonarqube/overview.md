**SonarQube (Server, Cloud)** brings code quality and security analysis to your Azure Pipelines, with the product of your choice:

- **[SonarQube Server][SQS]** _(formerly SonarQube)_ is a self-managed analysis tool that detects quality and security issues in 30+ languages, frameworks, and IaC platforms.
- **[SonarQube Cloud][SQC]** _(formerly SonarCloud)_ is a fully managed SaaS analysis solution, covering 45+ languages, frameworks, and IaC platforms. It is free for open-source projects and up to 50k lines of code, and you can [start a free 14-day trial][SQCSignup] of the Team tier.

Both products provide fix recommendations leveraging AI with Sonar's AI CodeFix capability. By integrating directly with your CI pipeline, your code is checked against an extensive set of rules that cover maintainability, reliability, and security issues on each branch and pull request.

_This extension replaces the former SonarQube Server and SonarQube Cloud extensions. If you use the SonarQube Cloud extension, see [Migrating from the SonarQube Cloud extension](#migrating-from-the-sonarqube-cloud-extension)._

![SonarQube in Your Workflow](img/tasks.png)

## Benefits of the SonarQube (Server, Cloud) extension

### Quality Gate™ Status Publishing

A Quality Gate is a Pass/Fail status indicator that clearly lets you know if your code is clean and safe. SonarQube comes with a default Quality Gate called Sonar Way™ that's built-in and ready to use. When you see a 'Green' Quality Gate, you know that your application is releasable and your team is hitting the mark! The Quality Gate provides the ability to know at each analysis whether an application passes or fails the release criteria. In other words, it tells you with every analysis whether your application is ready for production "quality-wise".

Example of a passing Quality Gate:

![Passed Quality Gate](img/sq-analysis-report-passed.png)

Example of a failing Quality Gate:

![Failed Quality Gate](img/sq-analysis-report-failed.png)

### Automatically Analyze Branches and Decorate Pull Requests

With SonarQube Cloud, or with a SonarQube Server [commercial edition][CE], this extension automatically analyzes all branches and pull requests, which enables early discovery of bugs and security vulnerabilities prior to a merge. Branches and pull requests get their own Quality Gate status, and analysis results are pushed to the relevant project branch in SonarQube. With SonarQube Server [Community Build][CB], you can analyze your main branch.

![Branches](img/branches.png)

It's easy to add non-disruptive code quality checks right into your Azure DevOps workflow. Simply add SonarQube to your build pipeline definition and you're on your way to only promoting quality code. SonarQube analyzes the code changes and decorates pull requests with comments and overall status -> _merge with confidence!_

![Build Config](img/Build-pipeline.png)

When a build is run on a pull request, the extension automatically publishes the Quality Gate status and configures the analysis to be pushed to the relevant project branch in SonarQube.

![PR-Decoration](img/pull-request-decoration.png)

**Important note**: to activate pull request decoration, you must specify a user token in the "General Settings > Pull Requests" administration page of your project in SonarQube Server or SonarQube Cloud.

Pull request analysis is **available for all Git repository providers in Azure DevOps**: Azure Repos Git, Bitbucket Cloud or GitHub.

## Additional Highlights

### Seamless integration with .NET solutions

C# and VB.NET analysis is simple and straightforward and only requires adding the **Prepare Analysis Configuration** and **Run Code Analysis** tasks to your build definition.

### Easy setup for Maven and Gradle projects

For Java, analyzing your source code is also very easy. It only requires adding the **Prepare Analysis Configuration** task and checking the **Run SonarQube (Server, Cloud) Analysis** option in the 'Code Analysis' panel in your Maven or Gradle task.

## SonarQube (Server, Cloud) extension details

This extension provides branch and pull request analysis along with:

- Two types of service connections, one for each product:
  - A **SonarQube Server** service connection, with the URL of your SonarQube Server and a token.
  - A **SonarQube Cloud** service connection, with the region of SonarQube Cloud (global, US or AU) and a token.
- Three build tasks to get your projects analyzed easily:
  - **Prepare Analysis Configuration:** Configures all the required settings prior to executing a build. This task is mandatory. Select the service connection of your product in this task. For .NET solutions or Java projects, this task helps SonarQube seamlessly integrate with MSBuild, Maven and Gradle tasks.
  - **Run Code Analysis:** Executes the source code analysis. This task isn't required for Maven or Gradle projects.
  - **Publish Quality Gate Result:** Displays the Quality Gate status in the build summary. This task is optional, as it may increase the overall build time.
- A **deployment gate**, **Check SonarQube Quality Gate**, to control your release pipelines with the Quality Gate status of the build. It requires the **Publish Quality Gate Result** task in the build.

The [SonarQube Server documentation][SQSDoc] and the [SonarQube Cloud documentation][SQCDoc] provide instructions on installing, configuring and using this extension.

## Migrating from the SonarQube Cloud extension

The SonarQube Cloud extension (`SonarCloudPrepare`, `SonarCloudAnalyze`, `SonarCloudPublish` and `SonarCloudQualityGateCheck` tasks) is replaced by this extension. Your SonarQube Cloud service connections keep working as they are: you don't have to recreate them, or to approve them again in your pipelines.

1. Install this extension. You can keep the SonarQube Cloud extension installed while you migrate: pipelines that use it keep working.
2. In each pipeline, replace the SonarQube Cloud tasks with the tasks of this extension. The inputs are the same.
3. In each release pipeline, replace the SonarQube Cloud deployment gate (see below).
4. Once all your pipelines are migrated, uninstall the SonarQube Cloud extension.

### Tasks in YAML pipelines

| SonarQube Cloud extension | SonarQube (Server, Cloud) extension |
| ------------------------- | ----------------------------------- |
| `SonarCloudPrepare@5`     | `SonarQubePrepare@10`               |
| `SonarCloudAnalyze@5`     | `SonarQubeAnalyze@10`               |
| `SonarCloudPublish@5`     | `SonarQubePublish@10`               |

For example:

```yaml
trigger:
  branches:
    include:
      - main
pool:
  vmImage: ubuntu-latest
steps:
  - checkout: self
    fetchDepth: 0 # Full history so SonarQube Cloud can compute blame and new code
  - task: SonarQubePrepare@10 # Previously SonarCloudPrepare@5
    inputs:
      SonarCloud: "<my-sonarqube-cloud-connection>" # e.g. "sonarcloud.io", "sonarqube.us", "sonarqube.au"
      organization: "<my-organization>"
      scannerMode: "cli"
      configMode: "manual"
      cliProjectKey: "<my-project-key>"
  - task: SonarQubeAnalyze@10 # Previously SonarCloudAnalyze@5
  - task: SonarQubePublish@10 # Previously SonarCloudPublish@5
    inputs:
      pollingTimeoutSec: "300"
```

Use the `SonarCloud` input for your SonarQube Cloud service connection, as with `SonarCloudPrepare@5`. If your pipeline sets the SonarQube Cloud service connection with the `SonarQube` input, rename it to `SonarCloud`: in this extension, the `SonarQube` input is for SonarQube Server service connections.

### Tasks in classic pipelines

In the pipeline editor, add the **Prepare Analysis Configuration**, **Run Code Analysis** and **Publish Quality Gate Result** tasks of this extension, select your SonarQube Cloud service connection and copy the settings of the former tasks. Then remove the former tasks.

### Deployment gate

If a release pipeline uses the **Check SonarQube Cloud Quality Gate** deployment gate (`SonarCloudQualityGateCheck`), replace it with **Check SonarQube Quality Gate** (`SonarQubeQualityGateCheck@10`):

1. In the release pipeline, open the **Pre-deployment conditions** of the stage and enable **Gates**.
2. Add the **Check SonarQube Quality Gate** gate.
3. Remove the **Check SonarQube Cloud Quality Gate** gate.

Both gates read the same Quality Gate status, published on the build by the **Publish Quality Gate Result** task, so the result is the same.

[SQS]: https://www.sonarsource.com/products/sonarqube/
[SQC]: https://www.sonarsource.com/products/sonarqube/cloud/
[SQCSignup]: https://www.sonarsource.com/products/sonarqube/cloud/signup/
[CB]: https://www.sonarsource.com/open-source-editions/sonarqube-community-edition/
[CE]: https://www.sonarsource.com/plans-and-pricing/sonarqube/
[SQSDoc]: https://docs.sonarsource.com/sonarqube-server/analyzing-source-code/scanners/sonarqube-extension-for-azure-devops/
[SQCDoc]: https://docs.sonarsource.com/sonarqube-cloud/analyzing-source-code/scanners/sonarcloud-extension-for-azure-devops/
