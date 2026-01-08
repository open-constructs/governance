# Governance Model

This document describes how the Open Construct Foundation makes decisions, manages projects, and operates as an organization.

## Governance Principles

The foundation's governance is guided by these principles:

1. **Openness:** Decisions are made transparently with community input
2. **Meritocracy:** Influence is earned through contributions
3. **Consensus-seeking:** We prefer consensus but can vote when needed
4. **Subsidiarity:** Decisions are made at the lowest appropriate level
5. **Inclusivity:** All voices are welcome and considered

## Organizational Structure

```
┌─────────────────────────────────────────────────────────┐
│                    Board of Directors                    │
│         (Strategic direction, governance, legal)         │
└─────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│  SIG: aws-    │   │  SIG: CDK Day │   │  SIG: cdk.dev │
│   cdk-lib     │   │               │   │               │
└───────────────┘   └───────────────┘   └───────────────┘
        │
        ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│  SIG: cdktn   │   │  SIG: projen  │   │  SIG: cdk-    │
│               │   │               │   │   serverless  │
└───────────────┘   └───────────────┘   └───────────────┘
```

## Decision-Making Levels

### Level 1: Individual Contributors

Contributors make day-to-day decisions about their own contributions:

- Implementation approaches for assigned issues
- Documentation improvements
- Bug fixes within established patterns

### Level 2: Maintainers

Maintainers make decisions about their projects:

- Pull request merges
- Release timing
- Feature prioritization
- Reviewer appointments
- Technical direction

### Level 3: Special Interest Groups

SIGs make decisions within their scope:

- Event planning (CDK Day)
- Community management (cdk.dev)
- Project roadmaps
- Cross-project coordination

### Level 4: Board

The board makes decisions about:

- Foundation strategy and direction
- New SIG or project adoption
- Budget and resources
- Policies and governance
- Legal and compliance matters
- Partnerships and relationships

## Decision-Making Process

### Lazy Consensus

Most decisions use lazy consensus:

1. A proposal is made publicly (GitHub issue, Slack, etc.)
2. The community has time to review and comment
3. If no objections are raised, the proposal is accepted
4. Silence is interpreted as agreement

**Timeframes:**
- Minor changes: 48 hours
- Significant changes: 7 days
- Major changes: 14 days

### Objections

When objections are raised:

1. The proposer and objector discuss the concerns
2. The proposal may be modified to address concerns
3. If consensus cannot be reached, escalate to voting

### Voting

When consensus cannot be reached:

1. A vote is called by a maintainer (project level) or board member (foundation level)
2. Clear options are presented
3. Voting period is announced (minimum 48 hours)
4. Simple majority wins unless otherwise specified

**Who can vote:**
- Project decisions: Project maintainers
- SIG decisions: SIG maintainers and leads
- Foundation decisions: Board members

## Proposal Process

### For Code Changes

1. Open an issue describing the proposed change
2. Discuss with maintainers and community
3. Submit a pull request
4. Address review feedback
5. Maintainer merges or requests changes

### For Policy Changes

1. Open a pull request to this governance repository
2. Announce on Slack for visibility
3. Allow comment period (minimum 14 days for significant changes)
4. Address feedback
5. Board approves for foundation-wide policies

### For New Projects or SIGs

1. Submit a proposal to the board including:
   - Purpose and scope
   - Alignment with OCF mission
   - Proposed governance
   - Initial maintainers
   - Resource requirements
2. Board reviews and discusses
3. Board votes on acceptance

## Conflict Resolution

### Technical Disagreements

1. Discuss in the relevant issue or PR
2. Seek input from other maintainers
3. Maintainers make a decision
4. Decisions can be revisited with new information

### Interpersonal Conflicts

1. Attempt direct resolution between parties
2. Involve a neutral maintainer as mediator
3. Escalate to board if needed
4. Code of Conduct violations follow enforcement procedures

### Governance Disputes

1. Raise concern with the board
2. Board discusses and mediates
3. Board makes binding decision
4. Appeals may be made to the full board

## Transparency

### Public by Default

The foundation operates publicly:

- Repositories are public
- Discussions happen in public channels
- Meeting notes are published
- Decisions are documented

### Private When Necessary

Some matters require privacy:

- Security vulnerabilities (until fixed)
- Personal information
- Code of Conduct investigations
- Legal matters
- Personnel decisions

## Amendments

### Governance Changes

Changes to this governance model require:

1. Pull request with proposed changes
2. 14-day comment period
3. Board review
4. Two-thirds board approval

### Emergency Changes

In exceptional circumstances, the board may make temporary governance changes with:

- Majority board approval
- Public announcement within 24 hours
- Review and permanent decision within 30 days

## SIG Governance

Each SIG may establish additional governance within these boundaries:

- Must not conflict with foundation policies
- Must be documented in the SIG directory
- Must be approved by the board

See individual SIG directories in `special-interest-groups/` for specific governance.

## Related Documents

- [CHARTER.md](./CHARTER.md) - Foundation charter and bylaws
- [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md) - Community behavior standards
- [CONTRIBUTING.md](./CONTRIBUTING.md) - Contribution guidelines
- [MEMBERSHIP.md](./MEMBERSHIP.md) - Roles and membership
- [SECURITY.md](./SECURITY.md) - Security policies

## Questions

For questions about governance:

- **Slack:** [cdk.dev](https://cdk.dev/)
- **GitHub:** Open an issue in the governance repository
- **Board:** Contact board members directly
