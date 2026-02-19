# Open Construct Foundation Announces First Release of CDK Terrain

**Colorado, USA / Reichenbach, Germany — February 19, 2026** — The Open Construct Foundation (OCF) today announces the first community release of **CDK Terrain (cdktn)**, the open, community-governed continuation of the Cloud Development Kit for Terraform (CDKTF).

This release marks the completion of the project's initial transition phase following HashiCorp's CDKTF deprecation announcement on December 10, 2025. Over the past two months, the community aligned on governance, naming, infrastructure, and release automation to ensure a stable and sustainable future for CDKTF users.

CDK Terrain v0.22.0 is now available:
[https://github.com/open-constructs/cdk-terrain/releases/tag/v0.22.0](https://github.com/open-constructs/cdk-terrain/releases/tag/v0.22.0)

Migration guide:
[https://cdktn.io/docs/release/upgrade-guide-v0-22](https://cdktn.io/docs/release/upgrade-guide-v0-22)

Provider dashboard:
[https://provider-dashboard.cdktn.io](https://provider-dashboard.cdktn.io)

---

## Transition milestones completed

Since December, the community has achieved several key milestones required to continue CDKTF under open stewardship:

**Project naming and alignment**
In January 2026, the community selected the name *CDK Terrain (cdktn)* through an open poll and formally announced the fork under the Open Construct Foundation.

**Provider continuity restored**
The first milestone re-enabled pre-built Terraform provider bindings, initially using the final CDKTF release as a peer dependency. This ensured CDKTF users could continue consuming updated Terraform providers from the registry without disruption.

With the February release, providers are now rebuilt independently and no longer require CDKTF as a peer dependency.
[https://provider-dashboard.cdktn.io](https://provider-dashboard.cdktn.io)

**Governance and ecosystem support established**
The project now operates under OCF governance with infrastructure and tooling support from multiple open-source partners:

* **Sentry** — error monitoring and telemetry continuity for CDK Terrain builds and usage
* **Mintlify** — documentation platform, deploy previews, and LLM-native developer experience
* **Depot.dev** — high-performance CI/CD runners enabling provider builds and multi-language releases

These partnerships allowed the community to preserve the original CDKTF telemetry, rapidly migrate documentation, and rebuild the complex provider and language packaging pipelines required for release.

---

## Migration feedback and compatibility

Early adopters report successful migrations with no infrastructure changes.

One migration test covering approximately 1,600 Terraform resources completed with:

> No changes. Your infrastructure matches the configuration.

The project aims to maintain full compatibility with existing CDKTF applications, allowing teams to migrate with minimal effort while retaining access to Terraform provider updates.

---

## Acknowledgements

This release was made possible by contributors who:

* restored the full CI/CD and test suite after the repository rename
* rebuilt provider bindings and language packaging pipelines
* migrated documentation and references
* validated migration paths across real-world infrastructures

The foundation also thanks early testers who provided detailed migration feedback.

---

## What's next

The next development phase focuses on:

* addressing inherited CVEs
* CI/CD and build performance improvements
* continued provider rebuild automation

The community is now inviting broader testing and adoption.

Slack:
[https://cdk.dev](https://cdk.dev)

---

## About the Open Construct Foundation

The Open Construct Foundation (OCF) is a non-profit organization dedicated to advancing the Cloud Development Kit ecosystem through community-driven initiatives and open governance.

The foundation connects practitioners across AWS CDK, projen, CDK for Kubernetes (cdk8s), and CDK Terrain, ensuring that infrastructure-as-code development remains open, collaborative, and sustainable.
