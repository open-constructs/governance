# ADR-0003: CDK Terrain License (MPL 2.0)

## Status

Accepted

## Date

2026-01-30

## Context

On December 10, 2025, HashiCorp announced the deprecation and archival of CDK for Terraform (CDKTF). The project was originally released under the Mozilla Public License 2.0 (MPL 2.0).

The Open Construct Foundation decided to fork CDKTF to continue its development as "CDK Terrain" (cdktn). A licensing decision was required for this fork.

Key considerations:

- **Original license compatibility:** CDKTF was released under MPL 2.0
- **HashiCorp's position:** HashiCorp encouraged community forks to continue development
- **Contributor continuity:** Existing contributors' rights must be respected
- **Foundation policy:** OCF's default license is Apache 2.0 (see ADR-0002)
- **Practical constraints:** Relicensing would require consent from all contributors

## Decision

CDK Terrain (cdktn) continues under the **Mozilla Public License 2.0 (MPL 2.0)**, the same license as the original CDKTF project.

## Rationale

### Why Continue with MPL 2.0?

1. **Legal continuity:** The original CDKTF codebase was contributed under MPL 2.0. Changing the license would require consent from all original contributors, which is impractical given the project's history and HashiCorp's archival.

2. **Respect for contributors:** Original CDKTF contributors agreed to MPL 2.0 terms. Continuing under the same license honors their contribution agreements.

3. **HashiCorp alignment:** HashiCorp explicitly encouraged community forks and continuation. Maintaining the original license demonstrates good faith stewardship.

4. **MPL 2.0 is suitable:** MPL 2.0 is a well-designed, OSI-approved license that balances openness with practical business considerations:
   - File-level copyleft (less restrictive than GPL)
   - Compatible with Apache 2.0 and GPL
   - Explicit patent grant
   - Clear contribution terms

5. **Precedent in ecosystem:** OpenTofu (Terraform fork) also maintains MPL 2.0 licensing, establishing a pattern for HashiCorp project continuations.

### Why Not Relicense to Apache 2.0?

While Apache 2.0 is OCF's default license, relicensing CDK Terrain was rejected because:

1. **Impractical consent process:** CDKTF had contributions from HashiCorp employees and external contributors over several years. Obtaining consent from all would be extremely difficult.

2. **Unnecessary friction:** MPL 2.0 is compatible with most use cases and does not create significant barriers for users or contributors.

3. **Community expectations:** Users and contributors familiar with CDKTF expect MPL 2.0 licensing.

### Understanding MPL 2.0

MPL 2.0 is a "weak copyleft" license:

| Aspect | MPL 2.0 Behavior |
|--------|-----------------|
| Modifications to existing files | Must be shared under MPL 2.0 |
| New files in the same project | Can use any license |
| Larger works | Can be combined with proprietary code |
| Patent grant | Yes, from contributors |
| Attribution | Required |

This makes MPL 2.0 practical for enterprise use while ensuring improvements to the core code remain open source.

## Consequences

### Positive

- Seamless continuity from CDKTF to CDK Terrain
- No legal complications from relicensing
- Maintains contributor trust and community goodwill
- Compatible with Terraform/OpenTofu ecosystem norms

### Negative

- Inconsistent with other OCF projects (Apache 2.0)
- File-level copyleft may concern some enterprise users (minimal real impact)
- Contributors must understand MPL 2.0 differs from other OCF projects

### Documentation Requirements

CDK Terrain documentation must clearly state:

1. The project is licensed under MPL 2.0 (not Apache 2.0)
2. This differs from other OCF projects
3. Link to the full MPL 2.0 license text

## Compliance

CDK Terrain must:

1. Maintain the original `LICENSE` file with MPL 2.0 text
2. Preserve all existing copyright notices from CDKTF
3. Add OCF copyright notices for new contributions:

```
// Copyright Open Construct Foundation
// SPDX-License-Identifier: MPL-2.0
```

4. Include notice in README that the project uses MPL 2.0

## References

- [Mozilla Public License 2.0](https://www.mozilla.org/en-US/MPL/2.0/)
- [MPL 2.0 FAQ](https://www.mozilla.org/en-US/MPL/2.0/FAQ/)
- [HashiCorp CDKTF Deprecation Announcement](https://www.hashicorp.com/blog)
- [Original CDKTF Repository](https://github.com/hashicorp/terraform-cdk)
- [OSI MPL 2.0](https://opensource.org/licenses/MPL-2.0)
