# GitHub Info

## Mona's editorial angle

Mona's website focuses on practical GitHub guidance backed by official references from:

- docs.github.com
- github.blog
- github.blog/changelog

## Current homepage themes

- GitHub collaboration basics: repositories, branches, pull requests, and merges.
- GitHub Copilot as an AI coding assistant across the IDE, CLI, and GitHub.
- GitHub Actions as the automation layer behind repository workflows.
- Agentic workflows: markdown-defined automation that runs in GitHub Actions with Copilot.
- Recent GitHub Blog and Changelog stories worth watching.

## Latest GitHub Updates

### Programmatic tool calling in GitHub Copilot

Copilot can chain dependent tool calls in a short JavaScript program instead of returning to the model after every step. Fewer round trips make multi-step tasks faster and cheaper, and every program still goes through your normal permission prompts.

- Public preview, off by default. Opt in through `/settings programmaticToolCalling on` in Copilot CLI (v1.0.123+), or the matching setting in the GitHub Copilot app (v1.7.0+), VS Code (v1.150.0+), or the Copilot SDK (v2.0.11+).

*Source: GitHub Changelog, December 10, 2026*

### Secret scanning for GitHub Actions workflow logs is generally available

Secret scanning now checks GitHub Actions workflow logs, alongside code, issues, wikis, discussions, and pull requests. Findings appear in the secret scanning alert list.

*Source: GitHub Changelog, December 8, 2026 (preview details from November 9, 2026)*

### Let GitHub Copilot interact with your browser

Browser use is in public preview in Copilot CLI, the GitHub Copilot app, VS Code, and JetBrains. Copilot can debug web apps in real time, automate browser tests, and complete web tasks alongside your other tools.

- Install the GitHub Copilot Chrome extension, enable browser use in your Copilot client, and confirm the extension shows Connected before you ask Copilot to use the browser.

*Source: GitHub Changelog, November 17, 2026*

### Wait for pull request events with GitHub CLI

With `gh` v2.105.0 or later, `gh event listen` waits for a pull request event, such as a submitted review, and prints it as JSON. Scripts and agents can use it instead of polling.

- It exits after the first event by default. Use `--count`, `--follow`, or `--timeout` to change that.
- Event Streams is in preview on GitHub.com and requires access from the waitlist.

*Source: GitHub Changelog, November 18, 2026*

### Secure your repository in two minutes with gh secure

The `gh secure` extension turns on the core security settings for a public repository in one pass. It gives maintainers a quick baseline without clicking through each setting.

*Source: GitHub Blog, December 8, 2026*

### Build once, run on any agent: A practical guide to agent skills

Agent skills capture repeatable engineering work in files your team can review and reuse. Tools, project context, and permissions still belong to the host that runs the skill.

*Source: GitHub Blog, November 12, 2026*

## Awesome Copilot Workflow Examples

Awesome Copilot collects example agentic workflows: markdown files with YAML frontmatter that set the trigger, permissions, engine, tools, and the safe outputs a run may create. They are useful starting points for your own repository automation.

### Relevance Check and Relevance Summary

A maintainer runs the `/relevance-check` slash command on an issue or pull request. The workflow posts one comment rating it as Still Relevant, Likely Outdated, or Needs Discussion, with evidence. A separate manual workflow compiles those results into one summary issue.

- It makes no repository changes. Its only action is a comment, and only admins, maintainers, and writers can run it.

*Source: Awesome Copilot workflows (github/awesome-copilot), checked December 11, 2026*

### Weekly Comment Sync

A weekly workflow looks for stale code comments and README snippets, makes text-only fixes, and opens one draft pull request for review. If nothing is stale, it ends with a no-op instead of opening a pull request.

- It does not change executable logic, identifiers, or tests, so reviewers can check the diff quickly.

*Source: Awesome Copilot workflows (github/awesome-copilot), checked December 11, 2026*

### Daily Issues Report

A weekday schedule summarizes new, closed, and stale issues into one report issue. It is the simplest pattern to copy: a schedule trigger, read-only permissions, and a single safe output.

*Source: Awesome Copilot workflows (github/awesome-copilot), checked December 11, 2026*

### Open Source Program Office (OSPO) workflows

Awesome Copilot also includes workflows for stale repository reports, organization health reports, monthly contributor metrics, and open source release compliance checks. Use them when you need recurring reports across many repositories.

- The release compliance checker runs when an issue is opened or when the `ospo-release-check` label is added, and posts its report as a comment.

*Source: Awesome Copilot workflows (github/awesome-copilot), checked December 11, 2026*
