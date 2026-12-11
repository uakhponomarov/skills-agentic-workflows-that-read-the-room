# GitHub Info

## Mona's editorial angle

Mona's website focuses on practical GitHub guidance backed by official references from:

- docs.github.com
- github.blog
- github.blog/changelog

## Current homepage themes

- GitHub collaboration basics: repositories, branches, pull requests, and merges.
- GitHub Copilot as an AI coding assistant across the IDE, CLI, and GitHub.
- GitHub Actions as the automation layer behind repository workflows, now including agentic workflows written in Markdown.
- Recent GitHub Blog and Changelog stories worth watching.

## Latest GitHub Updates

### Secret scanning covers GitHub Actions workflow logs

Secret scanning for GitHub Actions workflow logs is now generally available, so secrets printed in CI output can be detected.

Source: [GitHub Changelog](https://github.blog/changelog/), December 8, 2026

### Secure your repository in two minutes with gh secure

`gh secure` is a free command line extension that turns on the core security settings for a public repository in one pass.

Source: [GitHub Blog](https://github.blog/latest/), December 8, 2026

### Build once, run on any agent: A practical guide to agent skills

Agent skills capture repeatable engineering work in files teams can review and reuse. Tools, project context, and permissions stay specific to the host that runs them.

Source: [GitHub Blog](https://github.blog/latest/), November 12, 2026

### Git security vulnerabilities announced

Git is releasing updates for six security vulnerabilities affecting clones, reference handling, merges, binary patches, and imports.

Source: [GitHub Blog](https://github.blog/open-source/git/git-security-vulnerabilities-announced/), November 10, 2026

### GitHub Agentic Workflows are generally available

GitHub Agentic Workflows lets you automate reasoning-based tasks, such as issue triage, CI failure analysis, and documentation updates, using coding agents inside GitHub Actions.

- Define automation in Markdown. It compiles to standard Actions YAML and reuses your runner groups and policies.
- Agents run with read-only permissions by default in a sandboxed container. A threat detection job scans proposed changes before they are applied.
- Use GitHub Copilot or bring your own coding agent.

Source: [GitHub Changelog](https://github.blog/changelog/2026-10-28-github-agentic-workflows-generally-available/), October 28, 2026

### Learn from the Awesome Copilot workflow examples

The Awesome Copilot project publishes example agentic workflows you can read and adapt, including a daily issues report, a `/relevance-check` slash command, a weekly comment sync that opens a draft pull request, and OSPO reports for org health and stale repositories.

- Start from a small example, then tighten its permissions and safe outputs for your repository.

Source: [Awesome Copilot workflows](https://awesome-copilot.github.com/workflows/)
