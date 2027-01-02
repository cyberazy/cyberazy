# Hossein Abbasisardari · cyberazy

I’m a security researcher and penetration tester working on application security, software supply chains and AI agent oversight. I maintain [AppSec Research Library](https://cyberazy.github.io/appsec-research-library/) and contribute code and guidance to open source projects.

[HackerOne](https://hackerone.com/cyberazy) · [X](https://x.com/0_source) · [Merged contributions](https://github.com/search?q=author%3Acyberazy+is%3Apr+is%3Amerged+-user%3Acyberazy&type=pullrequests) · [Open pull requests](https://github.com/search?q=author%3Acyberazy+is%3Apr+is%3Aopen&type=pullrequests)

## Selected upstream work

| Project | Role | What changed |
| --- | --- | --- |
| [AI Model Router #111](https://github.com/PicadoLabs/ai-model-router/pull/111) | Author · [merged](https://github.com/PicadoLabs/ai-model-router/commit/d415016f85346c3d0a5522563e5dc84fd29303a3) | Limited the GitHub Actions workflow token to read-only repository contents, pinned actions to commit SHAs and added targeted Ruff checks for the Python backend. |
| [git-pkgs/vers #100](https://github.com/git-pkgs/vers/pull/100) | Author · [merged](https://github.com/git-pkgs/vers/commit/21b00614c7f588b643aac96763e3b1a50c113701) | Updated the npm parser to reject invalid endpoints before expanding hyphen ranges. Added 17 regression cases covering valid and malformed ranges. |
| [git-pkgs/manifests #214](https://github.com/git-pkgs/manifests/pull/214) | Author · [merged](https://github.com/git-pkgs/manifests/commit/ac3bdc0552ab4a676184f5b59177b55ac4224e6e) | Updated the Go parser to retain dependencies it can read from `setup.py` and flag unresolved declarations. Callers can distinguish an empty list from an incomplete inventory without executing Python. |
| [OWASP AI Security and Privacy Guide #344](https://github.com/OWASP/www-project-ai-security-and-privacy-guide/pull/344) | Author · [merged](https://github.com/OWASP/www-project-ai-security-and-privacy-guide/commit/afecc29f453cc03dbc74f271ca4bce9857883f62) | Added a ticket archival example showing why an agent should report a queued action as pending until the destination system confirms the change. |
| [Up For Grabs #6883](https://github.com/up-for-grabs/up-for-grabs.net/pull/6883) | Author · [merged](https://github.com/up-for-grabs/up-for-grabs.net/commit/ddbeebb3dc98a176aba45258e840a790e807090c) | Listed AppSec Research Library in the Up For Grabs directory so new contributors can find beginner-friendly issues, from checking citations to improving keyboard navigation. |
| [OWASP Cheat Sheet Series #3378](https://github.com/OWASP/CheatSheetSeries/pull/3378) | [Reviewer](https://github.com/OWASP/CheatSheetSeries/pull/3378#pullrequestreview-6519522285) · [merged](https://github.com/OWASP/CheatSheetSeries/commit/85f732f1f0874f23ed65d5c9fe371c8175cc14f2) | I clarified that pip’s `--require-hashes` requires locally recorded hashes even when the index supplies them. [Zureno confirmed applying my suggestion](https://github.com/OWASP/CheatSheetSeries/issues/3373#issuecomment-8136194131), and the maintainer [closed #3373 as complete](https://github.com/OWASP/CheatSheetSeries/issues/3373#issuecomment-8246037196). All 72 tests, both linters and the link checker passed on the reviewed commit. |
| [SPDX NTIA Conformance Checker #539](https://github.com/spdx/ntia-conformance-checker/pull/539) | [Reviewer](https://github.com/spdx/ntia-conformance-checker/pull/539#pullrequestreview-6555528924) · [Proposed tests](https://github.com/spdx/ntia-conformance-checker/pull/539#discussion_r5094439746) | With Codex, I proposed eight tests for SPDX 2.3 and 3.0.1 to check that either a PURL or a CPE 2.3 identifier suffices, while a blank PURL or SWID alone does not. All 631 tests passed on Linux with the proposed cases included. |
| [Envoy #50585](https://github.com/envoyproxy/envoy/discussions/50585) | [Discussion response](https://github.com/envoyproxy/envoy/discussions/50585#discussioncomment-21016767) | With Codex, I matched the SHA-256 of the Envoy binary in the v1.39.6 Linux/amd64 image to the published checksum and explained why that match leaves the base packages and the separate `su-exec` helper unverified. |
| [Supabase #56290](https://github.com/orgs/supabase/discussions/56290) | [Discussion response](https://github.com/orgs/supabase/discussions/56290#discussioncomment-21016755) | With Codex, I traced the Slim Postgres and PostgREST release indexes to their Linux/amd64 image digests and showed where the portable archives’ SPDX file lists fall short of a full image inventory. |

<details>
<summary>My six commits in manifests #214</summary>

- [cc746d1](https://github.com/git-pkgs/manifests/commit/cc746d1004be6fced4bc64f0d40bb818668ce2ab) Report incomplete dependency extraction
- [2c4d4dd](https://github.com/git-pkgs/manifests/commit/2c4d4dde869ca42b736d6fea52f443bbba72be30) Preserve extras with matching names
- [aa74fc4](https://github.com/git-pkgs/manifests/commit/aa74fc4e662539682e0a434ecc91d3095a15110e) Report unresolved fields while retaining dependencies
- [91cb0c8](https://github.com/git-pkgs/manifests/commit/91cb0c80fe12136b29e9cd84926189abc3ae8091) Handle mixed lists and unrecognized calls
- [c1b0a26](https://github.com/git-pkgs/manifests/commit/c1b0a26a5edb8c97a043f165aa72f51f04f50f8c) Limit repeated diagnostics within each requirement list
- [f0ee08f](https://github.com/git-pkgs/manifests/commit/f0ee08f0b14a5a87612cf290f4d05a7687a344bb) Deduplicate diagnostics by location and message

</details>

## [AppSec Research Library](https://github.com/cyberazy/appsec-research-library) · Maintainer

I built a [searchable bibliography](https://cyberazy.github.io/appsec-research-library/) for readers who want to cite security research scattered across blogs, talks and write-ups. The [first release](https://github.com/cyberazy/appsec-research-library/releases/tag/v1.0.0) preserves 737 entries across 35 categories. Grouping identical URLs gives readers 716 distinct sources from 276 authors.

- **Engineering.** My [Python build](https://github.com/cyberazy/appsec-research-library/blob/main/scripts/catalog.py) validates CSV records and generates BibTeX, JSON and yearly counts. [Tests](https://github.com/cyberazy/appsec-research-library/blob/main/tests/test_catalog.py) cover malformed records, duplicate URLs and export consistency. [GitHub Actions](https://github.com/cyberazy/appsec-research-library/blob/main/.github/workflows/library.yml) runs checks, publishes the site and audits links weekly.
- **Signed release.** I published [v1.1.0](https://github.com/cyberazy/appsec-research-library/releases/tag/v1.1.0) with Sigstore-signed SLSA provenance and [verified all four artifacts](https://github.com/cyberazy/appsec-research-library/blob/v1.1.0/CONTRIBUTING.md#review-and-release) against the source commit. The signature covers the site ZIP, both citation exports and the statistics file.
- **OpenSSF.** The project earned the [OpenSSF Best Practices Silver badge](https://www.bestpractices.dev/en/projects/18908/silver) on December 29, 2026. I documented [how a backup maintainer can continue releases](https://github.com/cyberazy/appsec-research-library/blob/main/GOVERNANCE.md#continuity). On December 30, 2026, [OpenSSF Scorecard](https://scorecard.dev/viewer/?uri=github.com/cyberazy/appsec-research-library) scored the project [7.5/10](https://api.scorecard.dev/projects/github.com/cyberazy/appsec-research-library?commit=978639c4e2cab098bb73ba1c6e00069c4896de0d).
- **Contributor review.** I reviewed and merged pull requests from six external contributors.
  - **Accessibility and display.** [shi1720 #3](https://github.com/cyberazy/appsec-research-library/pull/3) added a keyboard-accessible table of annual counts, [zimiDev #9](https://github.com/cyberazy/appsec-research-library/pull/9) restored keyboard focus after pagination and [wuzhihua99 #10](https://github.com/cyberazy/appsec-research-library/pull/10) added dark mode that follows the system theme.
  - **Documentation.** [jinshanshan1237 #15](https://github.com/cyberazy/appsec-research-library/pull/15) clarified when the published site requests the Hits.sh badge.
  - **CSV export.** [zgndia #38](https://github.com/cyberazy/appsec-research-library/pull/38) added a UTF-8 CSV download. [Codex-assisted checks](https://github.com/cyberazy/appsec-research-library/pull/38#issuecomment-8230101342) verified all 716 rows against the JSON export and tested escaping for spreadsheet formula prefixes.
  - **Citation search.** [zgndia #35](https://github.com/cyberazy/appsec-research-library/pull/35) added exact BibTeX key lookup. The [Codex-assisted review](https://github.com/cyberazy/appsec-research-library/pull/35#pullrequestreview-6550236485) covered keyboard navigation, year filtering and reset at a 320 CSS pixel viewport.
  - **Export tests.** [Ibeuk #26](https://github.com/cyberazy/appsec-research-library/pull/26) checked that BibTeX keys match JSON IDs, and [zgndia #32](https://github.com/cyberazy/appsec-research-library/pull/32) added a regression test for literal braces in BibTeX URLs.
- **Accessibility testing.** An AI agent ran the [Chrome and Windows Narrator checks](https://github.com/cyberazy/appsec-research-library/pull/9#issuecomment-8120132643). On the last page of filtered results, Narrator announced the range once and Tab moved to the first citation even when Next became disabled.

[How citation corrections work](https://github.com/cyberazy/appsec-research-library/commit/d73f01c646a4afc8e8c020e1204cabe97235b4c6) · [Browse starter issues](https://github.com/cyberazy/appsec-research-library/contribute) · [Related blog index](https://github.com/cyberazy/Blog-post)

## Other proposed changes

- [Inspect AI #7414](https://github.com/UKGovernmentBEIS/inspect_ai/pull/7414) — Resolve package sandbox files relative to the task module while keeping caller overrides relative to the launch directory. [Linux and Docker test results](https://github.com/UKGovernmentBEIS/inspect_ai/pull/7414#issuecomment-8082382877)
- [CVE Schema #510](https://github.com/CVEProject/cve-schema/pull/510) — Add client compatibility and release coordination guidance to the change proposal template.

## Background and research

I’ve worked in IT for about 12 years, including penetration testing and security work since 2019. I hold an MSc in Computer Systems Architecture and CEH, CompTIA Security+, CCNA and MTCNA certifications.

My research interests include web application security, AI agent evaluation, fuzzing, network security and coordinated disclosure. I welcome research collaborations and conversations about doctoral supervision. [Contact me on X](https://x.com/0_source) or open an issue for project feedback.
