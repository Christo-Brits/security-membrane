# Security Policy

## Reporting Vulnerabilities

If you discover a security vulnerability in the Security Membrane architecture — an attack path that bypasses the described controls — we want to hear about it.

### For Architecture Vulnerabilities
If you identify a theoretical attack path through the membrane's controls, please open a GitHub issue with the label `security-research`. Architecture-level vulnerabilities in an open specification benefit from public discussion.

### For Implementation Vulnerabilities
When reference implementation is available, if you discover a vulnerability in the running code that could be actively exploited, please report it privately:

1. **Do not** open a public issue
2. Email the details to christo.brits81@gmail.com
3. Include: attack description, reproduction steps, potential impact, suggested fix if you have one
4. Allow 90 days for a fix before public disclosure

## Scope

This policy covers:
- The Security Membrane specification (docs/SPEC.md)
- The threat mapping analysis (docs/THREAT_MAPPING.md)
- Any reference implementation code in this repository

## Recognition

Security researchers who identify valid vulnerabilities will be credited in the project's security acknowledgements (with permission).
