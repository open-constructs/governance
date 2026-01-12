Open Constructs Foundation
CDK Terrain (cdktn)
Press Release
Open Construct Foundation Announces CDK Terrain - Community-Driven Continuation of CDKTF

Colorado, USA / Reichenbach, Germany — 2025-01-09

The Open Construct Foundation (OCF) today announces CDK Terrain (cdktn), a community-driven continuation of the Cloud Development Kit for Terraform (CDKTF). Following productive discussions with HashiCorp, the foundation forked CDKTF, ensuring the project's future under open governance.

CDK Terrain enables developers to define Terraform infrastructure using familiar programming languages. The project will maintain full compatibility with existing CDKTF codebases, allowing current users to migrate with minimal effort. By preserving the core functionality that made CDKTF valuable, CDK Terrain ensures that investments in CDKTF-based infrastructure remain protected.

The foundation is actively forming a group of experienced maintainers to lead the project's development. Initial releases will support TypeScript and Python, with additional language support planned based on community demand and contributor availability. All development will take place in the open on GitHub under the Open Construct Foundation organization.

We invite CDKTF users and contributors to join us in shaping the future of CDK Terrain. Whether you are interested in contributing code, documentation, or simply providing feedback, your participation is valuable. Join the conversation on the cdk.dev Slack workspace (#cdk-terrain channel).

About the Open Construct Foundation

Founded in 2019, the Open Construct Foundation is a non-profit organization dedicated to advancing the Cloud Development Kit ecosystem through community-driven initiatives and open governance. The foundation serves as a central hub for the global CDK community, fostering collaboration and knowledge sharing among practitioners.

The OCF's activities include managing the cdk.dev Slack workspace, which connects thousands of developers worldwide, organizing the CDK Day conference that brings together community members and industry experts, and overseeing the Community-Driven AWS CDK Construct Library initiative that enables developers to share and reuse infrastructure components. The foundation's board includes the original creators of both CDK and CDKTF, ensuring deep technical expertise and vision guide its direction.

By providing neutral stewardship and supporting open collaboration, the OCF helps ensure that the CDK ecosystem remains accessible, innovative, and community-focused. The foundation connects practitioners across AWS CDK, projen, CDK for Kubernetes (cdk8s), and CDK Terrain (cdktn), creating a unified community that spans multiple infrastructure-as-code platforms.

Frequently Asked Questions

Q: What is CDK Terrain?

A: CDK Terrain (cdktn) is a community-driven continuation of the Cloud Development Kit for Terraform (CDKTF). It allows developers to define Terraform infrastructure using familiar programming languages like TypeScript and Python, synthesizing that code into standard Terraform JSON configuration.

Q: Why the name "CDK Terrain"?

A: The name "CDK Terrain" reflects the project's purpose of helping developers shape their infrastructure landscape. The abbreviation "cdktn" follows the established pattern of other CDK projects (cdk8s, cdktf) while establishing a distinct identity for the community-driven project.

Q: What is the relationship between CDK Terrain and CDKTF?

A: CDK Terrain is a community-driven fork of CDKTF, created with HashiCorp's blessing following their deprecation announcement. The project preserves the original codebase and commit history while enabling continued development under the Open Construct Foundation's stewardship.

Q: What is the relationship between CDK Terrain and OpenTofu?
A: OpenTofu is an independent, CNCF-hosted project focused on providing an open-source, Terraform-compatible CLI and ecosystem. CDK Terrain is governed by the Open Construct Foundation and is developed independently. 

The two projects are not formally affiliated. However, the relationship is open and constructive. The OpenTofu team has offered its guidance and expertise and is a helpful resource for discussions around compatibility, workflows, and ecosystem considerations.

Any interaction between CDK Terrain and OpenTofu is informal, community-driven, and non-exclusive. There are no commitments around feature prioritization, roadmap alignment, or long-term integration on either side.

Q: Does CDK Terrain support OpenTofu?
A: Yes. CDK Terrain is designed to remain compatible with both Terraform and OpenTofu.

CDK Terrain synthesizes standard Terraform configuration, allowing users to choose their preferred execution engine. At present, users can run CDK Terrain–generated output with either Terraform or OpenTofu without special configuration or feature gaps compared to the last CDKTF release.

One of the long-term goals of the CDK Terrain fork is to remove historical constraints that limited evolution in the original project, including slow adoption of newer Terraform features. Decisions about which features, versions, or execution engines to support will be guided by community needs, maintainer capacity, and ecosystem stability rather than fixed assumptions.

The Open Construct Foundation intends to remain pragmatic and transparent in these decisions, with the goal of supporting both ecosystems where it is feasible and sustainable to do so.

> CDK Terrain aims to remain execution-engine agnostic, enabling users to choose between Terraform and OpenTofu based on their operational and licensing preferences.

Q: Who will maintain CDK Terrain?

A: The Open Construct Foundation is actively forming a maintainer group consisting of experienced CDKTF users and contributors from the community. Maintainers will be selected based on their expertise, commitment, and alignment with the project's goals. The foundation provides oversight to ensure consistent governance and quality standards.

Q: Is CDK Terrain compatible with existing CDKTF projects?

A: Yes, CDK Terrain is designed as a drop-in replacement for CDKTF. Existing projects should work with minimal changes, primarily updating package names and imports. Detailed migration guides will be provided to assist users in transitioning their codebases.

Q: What Terraform providers will be supported?

A: CDK Terrain will support all Terraform providers leveraging provider generation tooling that CDKTF offered. An initial set of pre-built provider packages are published re-using a similar infrastructure to what Hashicorp offered. These repositories are managed by the https://github.com/cdktn-io/cdktn-repository-manager. The community will maintain popular provider packages, and users can continue to generate bindings for any Terraform provider.

Q: What programming languages will be supported?

A: Initial releases will support TypeScript and Python, the two most widely used languages in the CDKTF community. Support for additional languages (Java, C#, Go) will be added based on community demand and contributor availability.

Q: How will CDK Terrain be licensed?

A: CDK Terrain will be licensed under the Mozilla Public License 2.0 (MPL 2.0), the same license used by the original CDKTF project. This ensures continuity for existing users and maintains the project's open-source nature.

Q: What is the development roadmap?

A: The immediate focus is on establishing the project infrastructure, forming the maintainer group, and releasing an initial version that ensures compatibility with existing CDKTF projects. Subsequent releases will address bug fixes, security updates, and community-requested features. A detailed roadmap will be published once the maintainer group is established. All efforts are currently coordinated through the https://cdk.dev Slack workspace

Q: How can I migrate my existing CDKTF project to CDK Terrain?

A: Migration will primarily involve updating package names and imports in your project. The CDK Terrain documentation will include step-by-step migration guides for each supported language. The goal is to make migration as straightforward as possible while preserving your existing infrastructure code.

Q: How can developers contribute to CDK Terrain?

A: Developers can contribute by joining the community and help realise the project roadmap through collabarative and coordinated efforts. This will be crucial for establishing the new foundations for the CDK Terrain project. Join the #cdk-terrain channel on the cdk.dev Slack workspace to get started.

Q: Where can I find CDK Terrain documentation?

A: Documentation will be available on the project's GitHub repository at github.com/open-constructs/cdk-terrain. As the project matures, dedicated documentation sites will be established.

Q: How can I stay updated on CDK Terrain developments?

A: Developers can stay updated on CDK Terrain by following the project's GitHub repository and actively participating in community discussions on the cdk.dev Slack workspace.

Q: Will HashiCorp be involved in CDK Terrain?

A: HashiCorp has given their blessing for the community to fork CDKTF through this initiative. While HashiCorp is not directly involved in CDK Terrain's ongoing development, the foundation appreciates their support in enabling this community-driven continuation.

Q: What is the TerraConstructs/terraform-cdk Fork?

A: The TerraConstructs fork was an initial exploration to estimate the scale and help establish early ROADMAPs and risk assesments. This effort is now being hosted and coordinated together with the Open Constructs foundation.

Q: Can companies offer commercial support for CDK Terrain?

A: Yes, companies are welcome to offer commercial support services for CDK Terrain, enabling them to provide additional value to enterprise users who require dedicated assistance.

Q: What happens to existing CDKTF provider packages?

A: The community will maintain packages for popular Terraform providers. Provider packages will be published under the CDK Terrain namespace, and migration tooling will be provided to help users update their dependencies.
