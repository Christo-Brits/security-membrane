# Contributing to Security Membrane

Thank you for your interest in contributing to the Security Membrane project.

## How to Contribute

### Architecture Review
The most valuable contributions at this stage are architecture reviews. If you have experience in AI security, agent systems, or security engineering, we welcome your analysis.

To submit a review:
1. Read the [Security Membrane Spec v2.0](docs/SPEC.md) and [Threat Mapping Analysis](docs/THREAT_MAPPING.md)
2. Open an issue with the label `architecture-review`
3. Include specific sections you're reviewing and your assessment

### Gap Identification
The threat mapping identifies known gaps. If you identify additional gaps or attack vectors not covered by the current architecture:
1. Open an issue with the label `gap-analysis`
2. Reference the relevant OWASP ASI risk or Cisco threat category if applicable
3. Describe the attack vector and why current controls may be insufficient

### Security Research
Red team analysis of the architecture is actively encouraged. If you can identify a path from adversarial input to harmful action that bypasses the membrane's controls:
1. Open an issue with the label `security-research`
2. Describe the attack path step by step, referencing specific trust zones and controls
3. Suggest potential mitigations if you have them

### Implementation Contributions
Reference implementation will be coordinated via GitHub issues. When implementation begins:
1. Check open issues for available work items
2. Comment on an issue to claim it
3. Submit a pull request referencing the issue

### Documentation
Improvements to documentation clarity, diagrams, or examples are always welcome via pull request.

## Code of Conduct

Be respectful, constructive, and focused on improving the security of autonomous AI systems. We're all working toward the same goal: making autonomous agents safe enough to trust with real-world tasks.

## License

By contributing, you agree that your contributions will be licensed under the [Apache License 2.0](LICENSE).
