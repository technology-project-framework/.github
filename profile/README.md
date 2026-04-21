[<img src="https://github.com/technology-project-framework/.github/blob/main/images/logo.png?raw=true">](https://github.com/technology-project-framework)

## Welcome to the [ORGANISATION] GitHub Organisation!

The [ORGANISATION] platform was co-developed with cloud providers for unifying development and operations of machine learning and generative AI development use cases, providing a standardised solution for AI workflows.

This GitHub organisation contains the infrastructure definitions of the [ORGANISATION] platform, the services that run on it, and the CI/CD pipelines that deploy, update, and maintain them.

> [!IMPORTANT]
>
> If you wish to contribute to the [ORGANISATION] platform, please read the whole of this **README** and follow all onboarding guides before requesting to be added as a member of this organisation.

## 🔗 Quick Links

- [Microsoft Teams Community](https://teams.microsoft.com)
- [SharePoint Site](https://sharepoint.com)
- [Confluence Space](https://www.atlassian.com/software/confluence)
- [GitHub Organisation Owners](https://github.com)

## 🗺️ Getting Started

1. [Contributing Guidelines](#-1-contributing-guidelines)
    - [DevSecOps Best Practices & Guiding Principles](#️-devsecops-best-practices--guiding-principles)
        - [1. Infrastructure Deployment & Management](#-1-infrastructure-deployment--management)
        - [2. Source Code Management](#-2-source-code-management)
        - [3. Ways of Working](#️-3-ways-of-working)
2. [GitHub Repositories](#-2-github-repositories)
    - [1. Git Repository Naming Convention](#️-1-git-repository-naming-convention)
    - [2. Git Repository Creation Process](#-2-git-repository-creation-process)
    - [3. GitHub Teams Naming Convention](#-3-github-teams-naming-convention)

## 📄 1. Contributing Guidelines

[[Back to Top]](#%EF%B8%8F-getting-started)

The contributing guidelines outlined in the following sections are designed to ensure that the [ORGANISATION] platform is developed and maintained to the highest possible standard. Adherence to the guidelines is mandatory for all members of this organisation, and any engineers seeking to become members should ensure they are familiar with the guidelines before raising an access request to an [Organisation Owner](https://github.com).

## 🛠️ DevSecOps Best Practices & Guiding Principles

[ORGANISATION] aims to provide a scalable enterprise platform for the development of machine learning and generative AI use cases. In order to maintain an enterprise-level platform that is reliable, scalable, cost efficient, and security compliant: strong DevSecOps working practices must be maintained. This is to ensure that the team developing and maintaining the platform are striving for towards goals of continuous improvement, open communication and collaboration, automation, speed and agility, quality and reliability, and of course: business value.

### 📦 1. Infrastructure Deployment & Management

[[Back to Top]](#%EF%B8%8F-getting-started)

> [!IMPORTANT]
>
> #### Core Principles: Infrastructure Deployment & Management
>
> - All cloud infrastructure and services must be defined, deployed, and updated via Terraform.
> - All cloud infrastructure and service CIs must reside in the repository of the Terraform code that consumes them.
> - All Terraform deployments must be executed via CI/CD pipelines.
> - No infrastructure or service changes shall be made via cloud provider GUIs/CLIs outside of sandbox environments.
> - Engineers shall be granted only IAM roles corresponding to their job role, in-line with the *least privilege* principal.
> - All secret values (such as passwords, and access tokens) must be stored in a [ORGANISATION] approved secret store.

#### Infrastructure as Code (IaC)

Within [ORGANISATION] we develop, deploy, and update our platform infrastructure and services in-line with principles of Infrastructure as Code (IaC). Terraform is our preferred tooling for defining and deploying IaC definitions, and we inherently follow the declarative approach to deploying infrastructure that Terraform is based upon.

##### What is IaC?

Infrastructure as Code (IaC) is a practice of managing and provisioning IT infrastructure using code rather than manual process. It involves defining infrastructure configurations in machine-readable definition files, which can  be version-controlled and deployed automatically. This approach enables faster, more consistent, and repeatable infrastructure deployments, making it a good solution for managing enterprise platforms.

##### Declarative IaC

In IaC there are generally two approaches to defining desired infrastructure and services: **imperative**, and **declarative**.

An **imperative approach** is procedural, and the steps taken to achieve a desired infrastructure state are defined as procedural steps in a script, or a playbook. Ansible is an good example of an imperative IaC tool. It uses YAML-based playbooks to define a sequence of tasks, and each task modifies the state of a system. While an imperative approach to deploying and managing infrastructure offers flexibility (the ability control almost any system), it does not necessarily allow for a high level of consistency. This is because every time a procedural set of tasks is executed, each outcome could be different based upon how tasks are written. For example, if one task of a procedure fails, but the failure isn't caught and handled, a successful procedural execution could give a false-positive, and thusly a false view of the state of the system it is modifying.

A **declarative approach** is whereby the desired state of a system is defined in a machine-readable format (such as JSON, YAML, or HCL), and the declarative IaC tool (Terraform in our case) takes care of how that state is achieved. While declarative tools generally offer less flexibility (as they rely on community/enterprise managed libraries), they do allow for a much more consistent approach to deploying and managing infrastructure. [ORGANISATION] deploys it's infrastructure and services to mainstream cloud providers (for which there are mature enterprise managed libraries available), and for this reason, the benefits of increased consistency offered by Terraform allow [ORGANISATION] to maintain a scalable cloud platform.

> [!NOTE]
>
> Within [ORGANISATION], a declarative approach is taken to managing our infrastructure and services across the platform. This means that Terraform should be used everywhere possible, and writing custom automation scripts should be avoided, except for rare instances where processes cannot be managed by Terraform.

> [!TIP]
>
> #### Further Reading
>
> - https://www.redhat.com/en/topics/automation/what-is-infrastructure-as-code-iac
> - https://www.casperfeng.com/blog/imperative-vs-declarative-iac-ansible-and-terraform-insights

#### GitOps

##### What is GitOps?

GitOps automates the process of deploying and updating cloud infrastructure and services by using Git repositories to store configuration, and triggering automated deployments based on changes in these repositories.

##### Infrastructure as Code (IaC)

GitOps builds upon concepts of IaC by storing infrastructure and service definitions (e.g., Helm Charts, Terraform configurations) in Git repositories.

##### Declarative Approach

Instead of directly managing infrastructure through manual commands, GitOps focuses on defining the desired state of the system in configuration files stored in Git.

##### Git as the Source of Truth

Git repositories become the single source of truth for a system's desired state, and any changes to infrastructure or serivces are made through Git pull requests.

##### Automation and Reconciliation

GitOps uses CI/CD tools to monitor Git repositories for changes and automatically synchronises the actual state of a system with the desired state defined in Git.

##### Improved Collaboration and Efficiency

GitOps promotes collaboration between development and operations teams, streamlines deployments, and enhances the overall efficiency of infrastructure and service management.

##### Benefits

GitOps offers several advantages, including improved efficiency, enhanced security, faster deployments, better collaboration, and increased auditability due to the use of Git for version control and change tracking.

> [!TIP]
>
> #### Further Reading
>
> - https://about.gitlab.com/topics/gitops
> - https://github.blog/enterprise-software/devops/applying-gitops-principles-to-your-operations

### </> 2. Source Code Management

[[Back to Top]](#%EF%B8%8F-getting-started)

> [!IMPORTANT]
>
> #### Core Principles: Source Code Management
>
> - No commits shall be pushed directly to the default branch of any repository.
> - All commits must be merged into the default branch via an approved pull request.
> - The default branch of all repositories must have branch protection enabled.
> - Commit messages must contain meaningful descriptions in-line with guidelines on [Commit Message Format](#commit-message-format).
> - New branches created on any repository must adhere to guidelines on [Branching Strategy](#branching-strategy).

##### Commit Message Format

Repositories within this organisation implement automatic **CHANGELOG** generation based on commit messages adhering to the [Conventional Commits](https://www.conventionalcommits.org) standard. Commit messages are read by a release script located in the [lib-continuous-delivery-scripts](https://github.com), and based on meaningful commits messages: rich, meaningful changelogs are generated as part of an automatic release process handled by CI/CD pipelines.

Commit message should be structured as follows:

```
<type>: <description> [<optional Jira ticket>]

[optional body]

[optional footer(s)]
```

For example:

```
git commit -m "fix: Correct typo in main.tf [ADS-27617]"
```

> [!TIP]
>
> #### Further Reading
>
> - [https://www.conventionalcommits.org](https://www.conventionalcommits.org)

##### Branching Strategy

The default branch of all repositories msut be set to: `main`. This branch must have branch protection enabled requiring all changes to be merged into it via a pull request, and that all checks on pull requests have succeeded prior to merging.

New features and fixes must be created on branches that adhere to the following naming convention:

| Branch Type | Branch Naming Convention                |
|:----------- | :-------------------------------------- |
| New Feature | `feature/<MEANGINGFUL-NAME-OF-FEATURE>` |
| Fix         | `fix/<MEANGINGFUL-NAME-OF-FIX>`         |

##### Pull Requests

All pull requests must have a detailed description of the changes they contain before submitting. The goal of this is to provide enough context to a reviewer so that they can review changes without the need to schedule calls to receive explanations, this keeps the *time to production* on fixes and new features low.

##### GitHub Codeowners

All repositories within this organisation make use of the [Codeowners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) feature of GitHub, enabling control of changes to files via GitHub Teams.

Each repository should contain a **CODEOWNERS** file within the `.github` directory in the root of the repository. This file specifies which GitHub Teams within the [ORGANISATION] GitHub Organisation own files within the repository, and it is these teams that can approve pull requests with changes to these files.

Regardless of whether you are a customer of this platform, or a member of the core Platform Engineering team: you will need to be a member of specific GitHub Teams within the organisation in order to approve pull requests on specific flies.

Anyone can review the [GitHub Teams](https://github.com) set up for this organisation, and if an engineer believes there is a team they should be part of: they can reach out to an [Organisation Owner](https://github.com) to request they be added.

##### Pull Request Peer Reviews

When a pull request is created for proposed changes on a repository, a peer review will automatically be requested of members of the GitHub Team specified in the repository CODEOWNERS file. It is the responsibility of all members of a GitHub team to ensure requests are reviewed in a timely manner. Pull requests typically only require one approving review to be merged, however, having as many (qualified) members in a GitHub Team as possible ensures that there is always capacity within a team for peer reviews, regardless of the annual leave of engineers, regional holidays, and differences in time zone.

It is important that peer reviews are conducted correctly, as peer reviews are the last defence for catching any issues that may have gone undetected by automated testing.

> [!IMPORTANT]
>
> #### Pull Requests Review & Approval Guidelines
>
> - Pull requests must contain a detailed description of the changes contained within the pull request. If this is not present, a reviewer can push back and request that a description be added. Five minutes spent by an engineer writing a meaningful description of their work can spare a reviewer expending time trying to understand the purpose of a pull request, looking for test evidence, or having to reach out to the raiser over Microsoft Teams.
> - A reviewer must be confident that they understand the context of a pull request. Sometimes a pull request may contain changes on a repository that a reviewer has not worked on before. In this case, the reviewer should not approve the pull request, and instead suggest that another member of the team that is better suited review the pull request.
> - A reviewer must ensure that any automated tests and PR checks have completed and are successful before approving an pull request.
> - A reviewer must ensure that an adequate level of manual user testing has been performed on top of any automated testing in place.
> - A reviewer must ensure that proposed changes adhere to the [ORGANISATION] [DevSecOps Best Practices & Guiding Principles](#️-devsecops-best-practices--guiding-principles). For example, changes that contain secret values committed to code, or custom scripts being created where Terraform code could have been used should not be approved.
> - A reviewer should use the comments feature of GitHub Pull Request Peer Reviews to suggest changes. This helps the whole team to understand the process undertaken in honing a feature to a point where it is acceptable to merge into the `main` branch.
> - Engineers must not review or approve their own pull requests.

### 👷‍♀️ 3. Ways of Working

[[Back to Top]](#%EF%B8%8F-getting-started)

The following four principles are key to the success of any platform engineering team adopting modern DevSecOps working practices. Within [ORGANISATION] we use these principles to ensure that our platform (and the team maintaining it) are continually improving and refining in order to deliver a high-quality enterprise platform to our customers.

##### Collaboration

Encouraging close collaboration between development, operations, and other teams to ensure alignment and shared responsibility.

##### Continuous Improvement

Encouraging a mindset of continuous learning and improvement, where teams are constantly seeking ways to optimize their processes and tools.

##### Iterative Development

Breaking down the development process into smaller, manageable iterations, allowing for faster feedback loops and more frequent releases.

##### Agile Project Management

[ORGANISATION] implements the [SAFe 6.0](https://framework.scaledagile.com) framework for project management. Adhering to the Scaled Agile framework is what enables the success of the three previous points:

- [Daily Standups](https://www.atlassian.com/agile/scrum/standups) and [Sprint Demos](https://www.atlassian.com/agile/project-management/sprint-demo) allow for close collaboration and open communication between all members of the team on both current and completed work.
- [Sprint retrospectives](https://www.atlassian.com/agile/scrum/retrospectives) enable continuous improvement by allowing all members of the team a platform to raise concerns about topics that may need improvement, as well as suggesting possible solutions, and recognising success.
- [Backlog Refinement](https://www.atlassian.com/agile/scrum/backlog-refinement), [Sprint Review](https://www.atlassian.com/agile/scrum/sprint-reviews), and [Sprint Planning](https://www.atlassian.com/agile/scrum/sprint-planning) sessions allow for iterative development by reviewing and breaking down technical objectives into manageable tasks, and assigning those taks to appropriate members of the team based on skillset and capacity.

## <img height=22 src="https://github.com"></img> 2. GitHub Repositories

[[Back to Top]](#%EF%B8%8F-getting-started)

All source code for the [ORGANISATION] platform, and the services that run on it are stored in Git repositories on [ORGANISATION]'s GitHub Enterprise server in the GitHub organisation: [GitHub Organisation](https://github.com).

For details on the owners of the [ORGANISATION] GitHub organisation, please refer to: [GitHub Organisation Owners](https://github.com).

### 🖋️ 1. Git Repository Naming Convention

[[Back to Top]](#%EF%B8%8F-getting-started)

#### Scope Prefix

<table>
    <tr>
        <th>Scope Type</th>
        <th>Scope Prefix</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Core</td>
        <td>core</td>
        <td>Prefix for all repositories that relate to the [ORGANISATION] core platform</td>
    </tr>
    <tr>
        <td>Tenant</td>
        <td>tenant-[LM]-[PR]-[UC]</td>
        <td>Prefix for repositories owned and maintained by tenants of the [ORGANISATION] platform</td>
    </tr>
    <tr>
        <td colspan=3>
            <b>[LM]</b> = Local Market: mandatory<br>
            <b>[PR]</b> = Programme: optionally included in Scope Prefix if repository is scoped to a Programme<br>
            <b>[UC]</b> = Use Case: optionally included in Scope Prefix if repository is scoped to a Use Case
        </td>
    </tr>
</table>

#### Repository Naming Convention

<table>
    <tr>
        <th>Repository Type</th>
        <th>Naming Convention</th>
        <th>Examples</th>
        <th>Template</th>
    </tr>
    <tr>
        <td>Microservices<br><br></td>
        <td>[SCOPE]-[TARGET]-<b>microservices</b>-[NAME]<br><br></td>
        <td>
            <code>core-gcp-microservices-platform</code><br>
            <code>core-k8s-microservices-platform</code>
        </td>
        <td><a href=https://github.com>core-github-tpl-microservices</a><br><br></td>
    </tr>
    <tr>
        <td>Infrastructure<br><br></td>
        <td>[SCOPE]-[TARGET]-<b>infra</b>-[NAME]<br><br></td>
        <td>
            <code>core-gcp-infra-governance-gateway</code><br>
            <code>core-azure-infra-governance-gateway</code>
        </td>
        <td><a href=https://github.com>core-github-tpl-infra</a><br><br></td>
    </tr>
    <tr>
        <td>Terraform Module<br><br></td>
        <td>[SCOPE]-[TARGET]-<b>tf-module</b>-[NAME]<br><br></td>
        <td>
            <code>core-gcp-tf-module-storage-bucket</code><br>
            <code>core-zure-tf-module-storage-bucket</code>
        </td>
        <td><a href=https://github.com>core-github-tpl-tf-module</a><br><br></td>
    </tr>
    <tr>
        <td>Helm Chart<br><br></td>
        <td>[SCOPE]-<b>helm-chart</b>-[NAME]<br><br></td>
        <td>
            <code>core-helm-chart-harbour</code><br>
            <code>core-helm-chart-mlrun</code>
        </td>
        <td><a href=https://github.com>core-github-tpl-helm-chart</a><br><br></td>
    </tr>
    <tr>
        <td>Container Image<br><br></td>
        <td>[SCOPE]-<b>img</b>-[NAME]<br><br></td>
        <td>
            <code>core-img-google-cloud-sdk</code><br>
            <code>core-img-platform-deployer</code>
        </td>
        <td><a href=https://github.com>core-github-tpl-img</a><br><br></td>
    </tr>
    <tr>
        <td>Application<br><br></td>
        <td>[SCOPE]-<b>app</b>-[NAME]<br><br></td>
        <td>
            <code>core-app-pcs-interface</code><br>
            <code>tenant-uk-aia-ops-app-chatbot</code>
        </td>
        <td><a href=https://github.com>core-github-tpl-app</a><br><br></td>
    </tr>
    <tr>
        <td>API<br><br></td>
        <td>[SCOPE]-<b>api</b>-[NAME]<br><br></td>
        <td>
            <code>core-api-service-catalogue-proxy</code><br>
            <code>tenant-uk-aia-ops-api-chatbot</code>
        </td>
        <td><a href=https://github.com>core-github-tpl-api</a><br><br></td>
    </tr>
    <tr>
        <td>Shared Library<br><br></td>
        <td>[SCOPE]-<b>lib</b>-[NAME]<br><br></td>
        <td>
            <code>core-lib-cd-scripts</code><br>
            <code>core-lib-operations-pipelines</code>
        </td>
        <td><a href=https://github.com>core-github-tpl-lib</a><br><br></td>
    </tr>
    <tr>
        <td>Template<br><br></td>
        <td>[SCOPE]-[TARGET]-<b>tpl</b>-[NAME]<br><br></td>
        <td>
            <code>core-github-tpl-img</code><br>
            <code>tenant-uk-aia-ops-github-tpl-img</code>
        </td>
        <td>N/A<br><br></td>
    </tr>
    <tr>
        <td colspan=4>
            <b>[SCOPE]</b> = Scope is derived based on the Scope Prfix table above<br>
            <b>[TARGET]</b> = Target Infrastructure: <code>k8s</code>, <code>gcp</code>, <code>aws</code>, or <code>azure</code><br>
            <b>[NAME]</b> = Meaningful name describing the contents of the Git repository
        </td>
    </tr>
</table>

### 📑 2. Git Repository Creation Process

[[Back to Top]](#%EF%B8%8F-getting-started)

To ensure the above Git repository naming convention is adhered to, permissions for creating new Git repositories are restricted to GitHub organisation owners only. To request a new Git repository be created, reach out to an [ORGANISATION] [GitHub Organisation Owner](https://github.com) who will validate the name and purpose of the requested Git repository, and if it complies with the naming convention, create it.

### 👩‍💻 3. GitHub Teams Naming Convention

[[Back to Top]](#%EF%B8%8F-getting-started)

<table>
    <tr>
        <th>Team Type</th>
        <th>Naming Convention</th>
        <th>Purpose</th>
    </tr>
    <tr>
        <td>Core Platform Approvers</td>
        <td><code>core-platform-approvers</code></td>
        <td>Members can approve PRs for changes on sensitive platform files</td>
    </tr>
    <tr>
        <td>Core Platform Engineers</td>
        <td><code>core-platform-engineers</code></td>
        <td>Members can contribute to platform repositories</td>
    </tr>
    <tr>
        <td>Core ML Approvers</td>
        <td><code>core-ml-approvers</code></td>
        <td>Members can approve PRs for changes on sensitive data engineering files</td>
    </tr>
    <tr>
        <td>Core ML Engineers</td>
        <td><code>core-ml-engineers</code></td>
        <td>Members can contribute to data engineering repositories</td>
    </tr>
    <tr>
        <td>Operations Approvers</td>
        <td><code>operations-approvers</code></td>
        <td>Members can approve PRs for changes on deployment configs</td>
    </tr>
    <tr>
        <td>Operations Engineers</td>
        <td><code>operations-engineers</code></td>
        <td>Members can contribute to platform and data engineering repositories</td>
    </tr>
    <tr>
        <td>Tenant Approvers</td>
        <td><code>tenant-[LM]-[PR]-approvers</code></td>
        <td>Members can approve PRs for changes on files concerning a specific tenant</td>
    </tr>
    <tr>
        <td>Tenant Engineers</td>
        <td><code>tenant-[LM]-[PR]-engineers</code></td>
        <td>Members can contribute repositories concerning a specific tenant</td>
    </tr>
    <tr>
        <td>Tenants</td>
        <td><code>tenants</code></td>
        <td>Members can contribute to some platform and data engineering repositories</td>
    </tr>
    <tr>
        <td colspan=3>
            <b>[LM]</b> = Local Market<br>
            <b>[PR]</b> = Programme<br>
        </td>
    </tr>
</table>
