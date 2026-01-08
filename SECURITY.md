# Security Policy

The Open Construct Foundation takes security seriously. We appreciate the community's efforts to responsibly disclose security issues and will make every effort to acknowledge and address them promptly.

## Supported Versions

Security updates are provided for the latest major version of each actively maintained project. Check individual project repositories for specific version support information.

| Project | Supported Versions |
|---------|-------------------|
| aws-cdk-library | Latest major version |
| cdk-serverless | Latest major version |
| projen-pipelines | Latest major version |
| cdk-devops | Latest major version |
| cdktn | Latest major version |

## Reporting a Vulnerability

### Where to Report

**Do not report security vulnerabilities through public GitHub issues.**

Instead, please report security vulnerabilities via email to:

**security@the-ocf.org**

If you prefer encrypted communication, contact a board member on Slack for PGP key information.

### What to Include

Please include as much of the following information as possible:

- **Description:** A clear description of the vulnerability
- **Impact:** The potential impact of the vulnerability
- **Affected versions:** Which versions are affected
- **Reproduction steps:** Step-by-step instructions to reproduce the issue
- **Proof of concept:** Code or screenshots demonstrating the vulnerability
- **Suggested fix:** If you have ideas on how to fix the issue

### What to Expect

1. **Acknowledgment:** We will acknowledge receipt of your report within 48 hours

2. **Initial assessment:** Within 7 days, we will provide an initial assessment of the report and expected timeline

3. **Updates:** We will keep you informed of progress toward a fix

4. **Resolution:** Once the vulnerability is fixed, we will notify you and discuss public disclosure

5. **Credit:** With your permission, we will credit you in the security advisory

## Disclosure Policy

### Coordinated Disclosure

We follow a coordinated disclosure process:

1. Reporter submits vulnerability privately
2. We confirm and assess the vulnerability
3. We develop and test a fix
4. We prepare a security advisory
5. We release the fix and publish the advisory
6. After a reasonable period, full details may be published

### Disclosure Timeline

We aim to address security vulnerabilities within the following timeframes:

| Severity | Target Resolution Time |
|----------|----------------------|
| Critical | 7 days |
| High | 14 days |
| Medium | 30 days |
| Low | 90 days |

Actual timelines may vary based on complexity and coordination requirements.

## Security Practices

### For Maintainers

OCF project maintainers follow these security practices:

- **Dependency management:** Regular updates to dependencies
- **Code review:** All changes reviewed before merging
- **CI/CD security:** Secure build and release pipelines
- **Access control:** Minimal necessary permissions
- **Audit logging:** Track significant repository actions

### For Contributors

Contributors should:

- **Review dependencies:** Evaluate security of new dependencies
- **Avoid secrets:** Never commit credentials or secrets
- **Follow secure coding:** Apply OWASP guidelines
- **Report issues:** Report potential vulnerabilities privately

## Security Advisories

Security advisories are published through:

- GitHub Security Advisories on affected repositories
- The cdk.dev Slack workspace (#security channel)
- Foundation announcements

## Bug Bounty

The Open Construct Foundation does not currently operate a bug bounty program. However, we deeply appreciate security researchers who responsibly disclose vulnerabilities and will publicly acknowledge their contributions.

## Security Updates

### Staying Informed

To stay informed about security updates:

1. **Watch repositories:** Enable notifications on GitHub repositories
2. **Join Slack:** Join [cdk.dev](https://cdk.dev/) for announcements
3. **Subscribe to releases:** Enable release notifications on npm packages

### Applying Updates

When security updates are released:

1. Review the security advisory for impact assessment
2. Update affected packages promptly
3. Test your applications with the updated packages
4. Report any issues with the security fix

## Scope

This security policy applies to:

- All repositories under the `open-constructs` GitHub organization
- All repositories under the `the-ocf` GitHub organization
- Infrastructure operated by the foundation

Third-party dependencies and upstream projects (such as AWS CDK itself) have their own security policies.

## Questions

For questions about this security policy, contact:

- **Email:** security@the-ocf.org
- **Slack:** [cdk.dev](https://cdk.dev/)
