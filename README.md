# cyberazy

I’m a security researcher and bug bounty hunter with an MSc in Computer Systems Architecture and about 12 years in IT. I maintain [AppSec Research Library](https://github.com/cyberazy/appsec-research-library) and contribute to open-source software and security guidance.

## Project I maintain

**[AppSec Research Library](https://cyberazy.github.io/appsec-research-library/)** turns a collection of security articles, talks and write-ups into a searchable bibliography. One article can appear under several topics. The [first release](https://github.com/cyberazy/appsec-research-library/releases/tag/v1.0.0) preserves 737 entries across 35 categories and exports 716 distinct URLs for readers building a reference list.

- **Data and site.** My [Python build](https://github.com/cyberazy/appsec-research-library/blob/main/scripts/catalog.py) validates CSV records, groups exact URL matches and generates BibTeX, JSON and yearly counts. The [browser interface](https://github.com/cyberazy/appsec-research-library/tree/main/site) supports title, author and year searches.
- **Tests and releases.** I maintain [tests](https://github.com/cyberazy/appsec-research-library/blob/main/tests/test_catalog.py) for malformed records, duplicate URLs and export consistency. [GitHub Actions](https://github.com/cyberazy/appsec-research-library/blob/main/.github/workflows/library.yml) checks pull requests, deploys the site from main and runs a weekly link audit.
- **Community.** I added [per-record corrections and reader feedback](https://github.com/cyberazy/appsec-research-library/commit/d73f01c646a4afc8e8c020e1204cabe97235b4c6). You can [try a Zotero import](https://github.com/cyberazy/appsec-research-library/issues/1) or [browse contribution opportunities](https://github.com/cyberazy/appsec-research-library/contribute).

## Merged open source contributions

**[git-pkgs/manifests #214](https://github.com/git-pkgs/manifests/pull/214) · Python dependency parsing**

I updated the parser to keep the dependencies it can read from a `setup.py` file and report what it could not resolve. This lets callers distinguish a partial result from a complete inventory. [Upstream merge](https://github.com/git-pkgs/manifests/commit/ac3bdc0552ab4a676184f5b59177b55ac4224e6e)

<details>
<summary>My six commits in manifests #214</summary>

- [cc746d1](https://github.com/git-pkgs/manifests/commit/cc746d1004be6fced4bc64f0d40bb818668ce2ab) Report incomplete dependency extraction
- [2c4d4dd](https://github.com/git-pkgs/manifests/commit/2c4d4dde869ca42b736d6fea52f443bbba72be30) Preserve extras with matching names
- [aa74fc4](https://github.com/git-pkgs/manifests/commit/aa74fc4e662539682e0a434ecc91d3095a15110e) Report unresolved fields while retaining dependencies
- [91cb0c8](https://github.com/git-pkgs/manifests/commit/91cb0c80fe12136b29e9cd84926189abc3ae8091) Handle mixed lists and unrecognized calls
- [c1b0a26](https://github.com/git-pkgs/manifests/commit/c1b0a26a5edb8c97a043f165aa72f51f04f50f8c) Limit repeated diagnostics within each requirement list
- [f0ee08f](https://github.com/git-pkgs/manifests/commit/f0ee08f0b14a5a87612cf290f4d05a7687a344bb) Deduplicate diagnostics by location and message

</details>

**[OWASP AI Security and Privacy Guide #344](https://github.com/OWASP/www-project-ai-security-and-privacy-guide/pull/344) · Agent oversight**

I added an example about a help-desk tool that queues a request to archive a ticket. The agent should report the action as pending until the system confirms the ticket was archived. [Merged commit](https://github.com/OWASP/www-project-ai-security-and-privacy-guide/commit/afecc29f453cc03dbc74f271ca4bce9857883f62)

## Code reviews

**[OWASP Cheat Sheet Series #3378](https://github.com/OWASP/CheatSheetSeries/pull/3378) · Software supply chain security**

I [suggested a correction to the pip guidance](https://github.com/OWASP/CheatSheetSeries/pull/3378#pullrequestreview-6519522285) to distinguish hashes supplied by a package index from trusted hashes recorded locally. I ran all 72 tests, both linters and the link checker on the reviewed commit. All passed.

## Other upstream pull requests

| Status | Pull request | Proposed change |
| --- | --- | --- |
| Open | [Inspect AI #7414](https://github.com/UKGovernmentBEIS/inspect_ai/pull/7414) | Find the sandbox configuration beside the task module when loading a registered task from an installed package. |
| Open | [CVE Schema #510](https://github.com/CVEProject/cve-schema/pull/510) | Include coordination with affected client developers in the change proposal template. |
| Open | [AI Model Router #111](https://github.com/PicadoLabs/ai-model-router/pull/111) | Limit workflow permissions, pin actions to commits and add a Ruff check. |
| Closed without merge | [Inspect AI #7422](https://github.com/UKGovernmentBEIS/inspect_ai/pull/7422) | Handle answers wrapped in Markdown or LaTeX in pattern-based scoring. |

[Live PR status on GitHub](https://github.com/search?q=author%3Acyberazy+is%3Apr&type=pullrequests)

## Research interests

- **Offensive and web application security**: how real-world vulnerabilities are found, classified and exploited
- **LLM and AI-agent security**, and **AI-assisted vulnerability discovery**: building and evaluating agents that find bugs
- **Software security testing**: fuzzing and black-box testing
- **Network security**
- **Vulnerability disclosure**: coordinated disclosure and the bug bounty ecosystem

## Background

- Penetration tester and security specialist since 2019. Active bug bounty hunter on HackerOne ([cyberazy](https://hackerone.com/cyberazy))
- MSc, Computer Systems Architecture
- Certifications: CEH, CompTIA Security+, CCNA, MTCNA

## Other projects and reference forks

- [Blog-post](https://github.com/cyberazy/Blog-post): curated reading list of bug bounty and web security blogs, researchers and write-ups (CC0)
- [webhacklist](https://github.com/cyberazy/webhacklist): fork of an archive of the Top 10 Web Hacking Techniques nominees since 2006, kept as a reference
- [gepa](https://github.com/cyberazy/gepa) and [trailmark](https://github.com/cyberazy/trailmark): forks of tools I use with AI agents (reflective prompt/code optimization and source-code graph analysis)

In progress / planned (not yet published):

- **Open recon toolkit**: a sanitized version of my recon automation, with tests and CI
- **Technical report on lessons from real-world bug bounty findings**: an aggregated, anonymized analysis
- **agent-vuln-bench**: a reproducible benchmark for LLM agents on vulnerability discovery, run only against local, intentionally vulnerable targets

Private work (not public by design, since it relates to live programs): recon automation, a large library of security skills for AI agents, and notes on lessons learned from bug bounty reports.

## Tools

Web application testing, recon workflows, shell scripting, Claude Code, MCP-based security tooling, LLM agents for bug hunting, gepa, trailmark.

## Contact

- X: [@0_source](https://x.com/0_source)
- HackerOne: [cyberazy](https://hackerone.com/cyberazy)
- Interested in research collaboration or doctoral supervision enquiries? Please reach out via X or open an issue on one of my repositories.
