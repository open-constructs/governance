# ADR-0002: Software License (Apache 2.0)

## Status

Accepted

## Date

2026-01-30

## Context

The Open Construct Foundation develops and maintains multiple open-source software projects, like AWS CDK constructs and related tooling. A consistent, appropriate license is needed for these projects.

Key considerations include:

- **AWS CDK ecosystem compatibility:** The foundation's projects extend AWS CDK, which uses Apache 2.0
- **Enterprise adoption:** Large organizations need clear patent provisions and liability protections
- **Contributor protection:** Contributors need clarity on how their code may be used
- **Community expectations:** The CDK community has established norms around licensing
- **Construct Hub compatibility:** Published constructs should use licenses recognized by Construct Hub

## Decision

The Open Construct Foundation adopts **Apache License 2.0** as the default license for all software projects.

## Rationale

### Why Apache 2.0?

1. **AWS CDK alignment:** AWS CDK itself is licensed under Apache 2.0. Using the same license ensures complete compatibility and eliminates any licensing friction for contributions that may be upstreamed.

2. **Patent grant:** Apache 2.0 includes an explicit patent grant, protecting users and contributors from patent claims related to the licensed code. This is critical for enterprise adoption.

3. **Clear attribution requirements:** The license requires preservation of copyright notices and attribution, ensuring the foundation and contributors receive appropriate credit.

4. **Permissive without copyleft:** Unlike GPL, Apache 2.0 allows derivative works to be licensed differently, enabling broad commercial adoption while maintaining open-source principles.

5. **Industry standard:** Apache 2.0 is one of the most widely used open-source licenses, particularly in cloud-native and infrastructure projects.

6. **OSI approved:** The license is approved by the Open Source Initiative, meeting the Open Source Definition.

### Alternatives Considered

| License      | Reason Not Chosen                                              |
| ------------ | -------------------------------------------------------------- |
| MIT          | No patent grant; less protection for contributors and users    |
| GPL v3       | Copyleft requirement incompatible with AWS CDK ecosystem norms |
| BSD 3-Clause | No patent grant; less common in CDK ecosystem                  |
| MPL 2.0      | File-level copyleft; used for CDK Terrain (see ADR-0003)       |

### Comparison: Apache 2.0 vs MIT

While both are permissive licenses, Apache 2.0 was chosen over MIT because:

| Feature | Apache 2.0 | MIT |
|---------|------------|-----|
| Patent grant | Yes | No |
| Trademark provisions | Yes | No |
| State changes requirement | Yes | No |
| License file requirement | Yes | No |

The patent grant alone makes Apache 2.0 more suitable for infrastructure code that may implement patentable techniques.

## Consequences

### Positive

- Full compatibility with AWS CDK and broader ecosystem
- Patent protection for users and contributors
- Clear terms for enterprise legal review
- Familiar to CDK community contributors
- Constructs eligible for Construct Hub publication

### Negative

- More verbose than MIT (minimal impact)
- Requires NOTICE file maintenance for significant contributions
- No copyleft protection (intentional trade-off for adoption)

## Compliance

All OCF software projects must:

1. Include the full Apache 2.0 license text in a `LICENSE` file
2. Maintain a `NOTICE` file with required attributions
3. Include copyright headers in source files:

```
// Copyright Open Construct Foundation
// SPDX-License-Identifier: Apache-2.0
```

## Exceptions

Projects inherited from other organizations may retain their original license if:

- The original license is OSI-approved
- Relicensing would be impractical or impossible
- The license is documented in the project's README

See ADR-0003 for the CDK Terrain (MPL 2.0) exception.

## References

- [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)
- [AWS CDK License](https://github.com/aws/aws-cdk/blob/main/LICENSE)
- [Choose an Open Source License](https://choosealicense.com/licenses/apache-2.0/)
- [OSI Apache 2.0](https://opensource.org/licenses/Apache-2.0)
