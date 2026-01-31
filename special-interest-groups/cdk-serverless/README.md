# SIG: CDK Serverless

This Special Interest Group (SIG) oversees the development and maintenance of the CDK Serverless toolkit.

## About CDK Serverless

CDK Serverless is a toolkit that simplifies serverless application development using the AWS Cloud Development Kit (CDK). It combines project management features, higher-level constructs, and utility libraries for building serverless architectures.

The project is maintained by the Open Construct Foundation and was originally created by [Taimos](https://www.taimos.de/).

## Purpose

The CDK Serverless SIG focuses on:

- Providing L3 constructs for serverless architectures
- Simplifying REST and GraphQL API development
- Automating Lambda function and resolver generation
- Enabling type-safe serverless development
- Offering testing utilities for serverless applications

## Core Features

### API Development

- **REST APIs:** OpenAPI-driven API development with automatic Lambda integration
- **GraphQL APIs:** AppSync integration with automatic resolver generation
- **Type Safety:** Auto-completion for routes and resolvers

### Infrastructure

- **DynamoDB:** Single-table design infrastructure setup
- **Cognito:** Built-in authentication and authorization support
- **Monitoring:** Automatic monitoring for Lambda functions and APIs

### Testing

- **LambdaTestUtil:** Unit testing handlers in isolation
- **IntegTestUtil:** Integration testing for deployed applications
- **CloudFormation Outputs:** Automatic output generation for testing

## Key Resources

| Resource | Link |
|----------|------|
| GitHub Repository | [open-constructs/cdk-serverless](https://github.com/open-constructs/cdk-serverless) |
| NPM Package | [cdk-serverless](https://www.npmjs.com/package/cdk-serverless) |
| Slack Channel | #cdk-serverless on [cdk.dev](https://cdk.dev/) |

## How It Works

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  OpenAPI Spec   │     │  CDK Serverless │     │  AWS Resources  │
│  or GraphQL     │ ──► │  Constructs     │ ──► │  (API GW, Lambda│
│  Schema         │     │                 │     │   DynamoDB...)  │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

1. Define your API using OpenAPI specifications or GraphQL schemas
2. CDK Serverless generates Lambda function stubs and infrastructure
3. Implement your business logic in the generated handlers
4. Deploy using standard CDK workflows

## Getting Started

### Installation

```bash
npm install cdk-serverless
```

### Basic Usage

```typescript
import { RestApi } from 'cdk-serverless';

const api = new RestApi(this, 'MyApi', {
  openApiSpec: './api.yaml',
  // ... configuration
});
```

## Scope

- REST API constructs with OpenAPI integration
- GraphQL/AppSync constructs
- DynamoDB single-table constructs
- Lambda function generation and management
- Cognito authentication integration
- Monitoring and observability constructs
- Testing utilities and helpers

## Governance

### Contribution Roles

**Contributors**
- Report bugs and suggest improvements
- Submit new constructs and features
- Help with documentation and examples

**Reviewers**
- Review pull requests
- Maintain specific constructs
- Guide contributors on serverless best practices

**Maintainers**
- Oversee project direction
- Make release decisions
- Ensure compatibility with AWS CDK updates

### Quality Requirements

- Unit tests for all constructs
- Integration tests for deployment scenarios
- Documentation for public APIs
- Examples for common use cases

## Relationship to AWS CDK

CDK Serverless builds on top of aws-cdk-lib, providing higher-level (L3) constructs that combine multiple AWS resources into cohesive serverless patterns. It follows AWS CDK design principles and can be used alongside standard CDK constructs.

## Licensing

The project is released under the Apache 2.0 license.

## Contact

- Slack: [cdk.dev](https://cdk.dev/)
- GitHub Issues: [open-constructs/cdk-serverless/issues](https://github.com/open-constructs/cdk-serverless/issues)
