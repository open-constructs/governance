# SIG: Projen

This Special Interest Group (SIG) oversees projen-related projects within the Open Construct Foundation, including projen-pipelines and contributions to the broader projen ecosystem.

## About Projen

Projen is an open-source project generator created by Elad Ben-Israel (creator of AWS CDK). Often described as "CDK for software projects," projen synthesizes project configuration files from well-typed definitions written in code.

Unlike traditional scaffolding tools, projen is not a one-off generator. Synthesized files should never be manually edited—to modify your project setup, you interact with strongly-typed classes and execute projen to update configuration files.

## Purpose

The Projen SIG focuses on:

- Developing and maintaining projen-pipelines for CI/CD automation
- Contributing project types and components to the projen ecosystem
- Providing high-level abstractions for CDK-based deployments
- Enabling compliance-as-code and standardized project configurations

## Scope

### Projen Pipelines

The primary project under this SIG is [projen-pipelines](https://github.com/open-constructs/projen-pipelines), which provides high-level abstractions for defining continuous delivery (CD) pipelines for projen-managed projects.

**Key Features:**
- Automated CI/CD pipeline generation for multiple platforms (GitHub Actions, GitLab CI)
- Built-in proven configuration defaults
- Compliance-as-code integration
- Platform-agnostic pipeline definitions for easy migration between CI/CD systems
- Streamlined AWS infrastructure deployment
- Automated drift detection for CloudFormation/CDK stacks
- Flexible versioning strategies (git tags, commit counts, build numbers)
- Multi-account deployment support

**How It Works:**
```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  .projenrc.ts   │     │  projen synth   │     │  CI/CD Files    │
│  (Pipeline      │ ──► │  (Code          │ ──► │  (GitHub/GitLab │
│   Definition)   │     │   Generation)   │     │   Workflows)    │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

## Key Resources

| Resource | Link |
|----------|------|
| Projen (upstream) | [github.com/projen/projen](https://github.com/projen/projen) |
| Projen Pipelines | [github.com/open-constructs/projen-pipelines](https://github.com/open-constructs/projen-pipelines) |
| Projen Documentation | [projen.io](https://projen.io/) |
| NPM Package (pipelines) | [projen-pipelines](https://www.npmjs.com/package/projen-pipelines) |
| Slack Channel | #projen on [cdk.dev](https://cdk.dev/) |

## Supported Languages

Projen and projen-pipelines support multiple programming languages:

- TypeScript / JavaScript
- Python
- Java
- Go

## Getting Started

### Using Projen Pipelines

```typescript
import { AwsCdkTypeScriptApp } from 'projen/lib/awscdk';
import { GithubCDKPipeline } from 'projen-pipelines';

const project = new AwsCdkTypeScriptApp({
  // ... your project config
});

new GithubCDKPipeline(project, {
  stages: [
    { name: 'dev', account: '111111111111', region: 'eu-central-1' },
    { name: 'prod', account: '222222222222', region: 'eu-central-1' },
  ],
});

project.synth();
```

### Contributing to Projen

The upstream projen project welcomes contributions. See the [projen contributing guide](https://github.com/projen/projen/blob/main/CONTRIBUTING.md) for details.

## Governance

### Contribution Roles

**Contributors**
- Report bugs and suggest improvements
- Submit new features and pipeline components
- Help with documentation

**Reviewers**
- Review pull requests
- Maintain specific areas of the codebase
- Guide contributors on best practices

**Maintainers**
- Oversee project direction
- Make release decisions
- Coordinate with projen upstream maintainers

## Relationship to Upstream Projen

The Open Construct Foundation maintains projen-pipelines as a complementary project to the upstream projen. Contributions that benefit the broader ecosystem may be proposed upstream, while OCF-specific extensions remain in the projen-pipelines repository.

## Future Vision

While currently focused on AWS CDK deployments, the project aims to expand to support:

- Diverse application types beyond CDK
- Multi-cloud deployments
- Framework-agnostic scenarios
- Additional CI/CD platforms

## Contact

- Slack: #projen on [cdk.dev](https://cdk.dev/)
- GitHub Issues: [open-constructs/projen-pipelines/issues](https://github.com/open-constructs/projen-pipelines/issues)
