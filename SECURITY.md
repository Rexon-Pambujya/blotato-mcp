# Security Policy

Blotato takes the security of our users' accounts and data seriously. The Blotato MCP server can publish posts, send DMs, and read comments and messages on the social accounts our users connect, so we treat reports about it as a high priority.

This policy explains what's in scope, how to report a vulnerability, and what to expect after you do.

## Supported versions

The Blotato MCP server runs as a hosted service at `https://mcp.blotato.com/mcp`. There's nothing to install or self-host, so only the current deployment is supported. Security fixes roll out to all users at once. You don't need to update anything on your side unless we ask you to, for example by rotating an API key.

## Scope

This policy covers:

* The hosted MCP server at `mcp.blotato.com`, including its tools, OAuth 2.1 sign-in, and API key authentication
* The Blotato web app at `my.blotato.com` and the Blotato API that the MCP server calls
* The files in this repository (`server.json`, `mcp.json`, `.mcp.json`)

We especially want to hear about:

* Reading or changing another Blotato user's accounts, posts, schedules, comments, DMs, or automations
* Flaws in the OAuth flow, such as token leakage, open redirects, or skipping the consent screen
* Ways to obtain, guess, or reuse API keys or access tokens that aren't yours
* Server-side request forgery (SSRF) through tools that fetch URLs, such as content extraction or media upload
* A tool acting on a different social account than the one requested

### Out of scope

* Vulnerabilities in third-party MCP clients (such as Claude, ChatGPT, Cursor, or VS Code) or in social platforms' own APIs. Please report those to the vendor.
* Prompt injection that only leads an AI client to do something the signed-in user is already allowed to do. If it lets an attacker cross into another user's account or bypass Blotato's permission checks, it's in scope.
* Attacks that need a stolen API key, a compromised device, or physical access
* Denial of service, load testing, or rate limit testing
* Missing security headers or cookie flags with no demonstrated impact
* Social engineering, phishing, or attacks on Blotato staff
* Self-XSS and other issues with no realistic impact on other users
* Unverified output from automated scanners

## Reporting a vulnerability

**Please don't report security vulnerabilities through public GitHub issues, discussions, or pull requests.**

Report privately in one of these ways:

* **GitHub:** [Open a private security advisory](https://github.com/blotato/blotato-mcp/security/advisories/new) on this repository.
* **Email:** Send details to [support@blotato.com](mailto:support@blotato.com) with "Security" in the subject line.

Include as much of the following as you can:

* A description of the issue and its impact
* The affected tool, endpoint, or URL
* Steps to reproduce, with a proof of concept if possible
* The MCP client and sign-in method you used (OAuth or API key)
* The Blotato account you tested with, so we can find the related logs

Don't include real API keys, access tokens, or other users' data in your report. If you come across someone else's credentials, tell us where you found them and don't use them.

### AI-assisted reports

AI-assisted research is welcome if you've checked the findings yourself. Reports that look AI-generated and lack working reproduction steps or a realistic impact may be closed without a detailed reply.

## What to expect

We'll confirm we received your report, investigate it, and keep you updated until it's resolved. We prioritize fixes by severity and will let you know when a fix is live.

## Disclosure

We follow coordinated disclosure. Please give us a reasonable chance to fix the issue before sharing it publicly, and agree on a disclosure date with us. Once a fix is live, we may publish a GitHub security advisory and credit you by name or handle, unless you'd rather stay anonymous.

We don't run a paid bug bounty program at this time.

## Research guidelines

While researching:

* Use only Blotato accounts and social accounts you own or have permission to use.
* Don't access, change, or delete other users' data. If you reach it by accident, stop, delete anything you retrieved, and tell us in your report.
* Don't publish posts, send DMs, or leave comments for people who haven't agreed to take part.
* Don't degrade the service for other users, including through spam or high-volume automated testing.

We won't take legal action against good-faith research that follows this policy. If you're unsure whether something is allowed, email us before you test.

## Other issues

For bugs, account, billing, or connection problems that aren't security issues, email [support@blotato.com](mailto:support@blotato.com).
