# Security Policy

## Reporting a Vulnerability

**Please do not open a public issue, pull request, or public Discord message about a security vulnerability.**

1. If the repository has GitHub Private Vulnerability Reporting enabled, report it privately via the repository's **Security** tab -> **Report a vulnerability**.
2. If Private Vulnerability Reporting is not enabled on that repository yet, contact `@dailker` (org owner) or a repository maintainer privately via direct message on [Discord](https://discord.gg/NW2YZACf4k).

## What to Include

- What an attacker can do and what preconditions are required (for example, unauthenticated vs. authenticated user).
- The affected file, line, or endpoint on current `main`.
- Minimal reproduction steps (a failing test, `curl` command, or small proof of concept).
- A suggested fix, if you have one.

## Response & Disclosure

We are a volunteer-maintained open-source organization:

- We aim to acknowledge reports within a few days.
- Once a fix is merged, we will coordinate disclosure and credit you unless you prefer to remain anonymous.

## Scope & Safe Testing

- Test against a local build whenever possible.
- Do not test denial-of-service floods or access other users' data on live hosted instances.
