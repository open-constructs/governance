# SIG: AWS CDK Community Library

This Special Interest Group (SIG) oversees the development and maintenance of the Community-Driven CDK Construct Library.

## Purpose

The AWS CDK Library SIG is responsible for building and maintaining a trusted, community-driven collection of L2 and L3 constructs for AWS CDK. This initiative was launched in February 2024 to address the growing need for higher-level constructs as the AWS CDK team encourages community-driven development.

## Scope

- Development of new L2 and L3 constructs
- Review and approval of community contributions
- Maintenance and security updates for existing constructs
- Coordination with AWS CDK core team for potential upstream adoption
- Documentation and best practices for construct development

## Key Resources

| Resource | Link |
|----------|------|
| Website | [open-constructs.org](https://www.open-constructs.org/) |
| GitHub Repository | [open-constructs/aws-cdk-library](https://github.com/open-constructs/aws-cdk-library) |
| Slack Channel | #community-construct-library on [cdk.dev](https://cdk.dev/) |
| NPM Package | [@open-constructs/aws-cdk](https://www.npmjs.com/package/@open-constructs/aws-cdk) |

## Governance

### Design Principles

All constructs in this library must:

- Maintain consistency across the library for ease of understanding
- Follow AWS CDK contributing guides and design patterns
- Require minimal changes for potential AWS CDK core library integration
- Use readonly properties in props interfaces
- Be named after the AWS resources they create
- Extend the `Resource` class from `aws-cdk-lib`
- Include appropriate `.grant*()` IAM permission methods

### Contribution Roles

**Contributors**
- Report bugs and suggest improvements
- Submit new constructs for review
- No formal requirements to participate

**Reviewers**
- Maintain specific constructs
- Review pull requests
- Lead technical discussions
- Must have prior CDK contribution experience

**Maintainers**
- Oversee project direction and quality
- Make strategic decisions
- Selected from experienced reviewers

### Quality Requirements

**Unit Tests**
- Fine-grained assertion tests
- Target 100% code coverage
- Test default values, conditionals, and overrideable properties

**Integration Tests**
- Cover basic deployment scenarios
- Can be skipped for resources with extended creation time

**Pull Request Format**
- Follow conventional commits: `feat`, `fix`, `chore`, `ci`, `docs`, `style`, `refactor`, `test`, `revert`
- Include module scope: `feat(aws-s3): description`
- Use lowercase titles (except "Revert")

## Getting Started

### For Users

```bash
npm install @open-constructs/aws-cdk
```

### For Contributors

1. Fork the repository
2. Install dependencies: `npm install`
3. Build the project: `npm run build`
4. Create a new construct following the bootstrap process:
   - Create directory: `./src/${CONSTRUCT_NAME}`
   - Create empty barrel: `./src/${CONSTRUCT_NAME}/index.ts`
   - Run `npm run default`

## Licensing

The library is released under the Apache 2.0 license.

## Adoption Path

Successful community constructs may be adopted into the official AWS CDK library. When this happens, the community version will be deprecated with appropriate migration guidance.

## Contact

- Slack: #community-construct-library on [cdk.dev](https://cdk.dev/)
- GitHub Issues: [open-constructs/aws-cdk-library/issues](https://github.com/open-constructs/aws-cdk-library/issues)
