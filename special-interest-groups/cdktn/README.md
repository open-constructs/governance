# SIG: CDK Terrain (cdktn)

This Special Interest Group (SIG) oversees CDK Terrain, the community continuation of CDK for Terraform (CDKTF) following HashiCorp's deprecation announcement.

## Background

On December 10, 2025, HashiCorp announced the sunset and archival of CDKTF, citing lack of product-market fit at scale. The project was released under the Mozilla Public License (MPL), with HashiCorp encouraging community forks to continue development independently.

The Open Construct Foundation responded by announcing exploration of options to continue CDKTF development under community-driven stewardship, ensuring the CDK ecosystem remains complete with support for multi-cloud infrastructure.

## Purpose

CDK Terrain aims to:

- Continue maintenance and development of CDKTF as an open-source project
- Provide a reliable path forward for existing CDKTF users
- Keep the CDK ecosystem complete (AWS CDK, cdk8s, CDK Terrain, Projen)
- Enable multi-cloud infrastructure as code using familiar programming languages

## Scope

- Fork maintenance and ongoing development of the CDKTF codebase
- Security patches and bug fixes
- Community-driven feature development
- Documentation and migration guides
- Provider compatibility maintenance
- Integration with OpenTofu and Terraform

## Key Resources

| Resource | Link |
|----------|------|
| Original CDKTF Repository | [hashicorp/terraform-cdk](https://github.com/hashicorp/terraform-cdk) |
| OCF Fork | [open-constructs/cdk-terrain](https://github.com/open-constructs/cdk-terrain) |
| Slack Channel | #cdk-terrain on [cdk.dev](https://cdk.dev/) |
| HashiCorp CDKTF Docs | [developer.hashicorp.com/terraform/cdktf](https://developer.hashicorp.com/terraform/cdktf) |

## Supported Languages

CDK Terrain maintains support for defining infrastructure in:

- TypeScript
- Python
- Java
- C#
- Go

## How CDK Terrain Works

CDK Terrain leverages the CDK (constructs) programming model to allow developers to define infrastructure using familiar programming languages. It synthesizes to Terraform/OpenTofu configuration (JSON), which can then be applied using standard Terraform/OpenTofu workflows.

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Your Code      │     │  CDK Terrain    │     │  Terraform/     │
│  (TS/Python/    │ ──► │  Synthesis      │ ──► │  OpenTofu       │
│   Java/C#/Go)   │     │  (synth)        │     │  (tf apply)     │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

## Governance

### Relationship with HashiCorp

The Open Construct Foundation is in active dialogue with HashiCorp regarding community stewardship of CDKTF. The goal is to maintain the project under open governance while respecting the original licensing terms.

### Contribution Roles

**Contributors**
- Report bugs and submit fixes
- Propose new features
- Help with documentation

**Reviewers**
- Review pull requests
- Maintain specific areas of the codebase
- Guide contributors

**Maintainers**
- Oversee project direction
- Make release decisions
- Coordinate with the OCF board

## Migration from CDKTF

For existing CDKTF users, migration guidance will be provided as the project matures. The goal is to minimize disruption for current users while ensuring long-term sustainability.

## Relationship to Other Projects

### OpenTofu

CDK Terrain aims to support both Terraform and OpenTofu as backend engines, providing flexibility for users regardless of their preferred Terraform-compatible tool.

### AWS CDK

CDK Terrain shares the construct programming model with AWS CDK, allowing developers familiar with AWS CDK to easily adopt CDK Terrain for multi-cloud scenarios.

### TerraConstructs

The community has also developed [TerraConstructs](https://terraconstructs.dev/), which provides L2 constructs for CDK Terrain similar to what aws-cdk-lib provides for AWS CDK.

## Current Status

CDK Terrain is in active development. Updates are shared through:

- The cdk.dev Slack workspace
- Open Construct Foundation announcements
- This governance repository

## Getting Involved

1. **Join the discussion:** Connect via #cdk-terrain on [cdk.dev](https://cdk.dev/) Slack
2. **Watch the repositories:** Star and watch the GitHub repositories for updates
3. **Contribute:** Help with code, documentation, or community support
4. **Share feedback:** Let us know your use cases and requirements

## Licensing

CDK Terrain continues under the Mozilla Public License (MPL) 2.0, consistent with the original CDKTF licensing.

## Contact

- Slack: #cdk-terrain on [cdk.dev](https://cdk.dev/)
- GitHub: [open-constructs/cdk-terrain](https://github.com/open-constructs/cdk-terrain)
