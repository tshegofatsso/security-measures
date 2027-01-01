# Global Security Advisory Monitoring and Measures

This repository implements automated security practices based on the GitHub Global Security Advisory Database.

## Recent Critical Severity Advisories (as of 2027-01-01)

### Critical
- **SGLang** (GHSA-cpqq-22v3-2wfm / CVE-2026-15978): Unauthenticated model weight exfiltration and tampering through distributed weight-transfer endpoints. Affects pip package sglang >= 0.4.0, < 1.0.0. Fixed in 1.0.0. Restrict endpoints or upgrade immediately if exposed.
- **Ruby debug** (GHSA-7r39-x8rp-x2hf / CVE-2026-162279 and GHSA-wg5r-4h8f-3w25 / CVE-2026-162280): Remote debugger cookie bypass allowing arbitrary code execution. Affects rubygems debug < 1.11.2 (and related ranges). Fixed in 1.11.2. Do not rely on cookie for access control; bind to localhost or UNIX socket.
- **AVideo** (GHSA-rc5x-vh5v-473f / CVE-2026-64625): Incomplete fix for prior command injection; execAsync() re-wrapping enables OS command injection. Affects composer wwbn/avideo <= 29.0. Fixed in 29.1.0.
- **pypi-publish Action** (GHSA-5xjx-3w67-w9x9): Revocation of CA in Sigstore chain for Trusted Publishing. Affects actions pypa/gh-action-pypi-publish <= 1.14.2. Fixed in 1.14.3+.
- **conflibot** (GHSA-2qvg-qr73-mqxp / CVE-2026-55158): Command injection via crafted PR branch names under pull_request_target. Affects actions wktk/conflibot < 1.2.1. Fixed in 1.2.1 / 2.0.0. Avoid pull_request_target with untrusted refs.

### High (selected)
- **plumber** (GHSA-w2xj-4v44-6rqr): RCE and arbitrary file read from untrusted repositories via config. Affects actions getplumber/plumber <= 0.3.86. Fixed in 0.3.87.
- **CredSweeper Action** (GHSA-q5pw-pp6j-mvfc): Argument injection allowing arbitrary command execution. Affects actions Samsung/CredSweeper >= 1.11.6, < 1.17.0. Fixed in 1.17.0.

## Implemented Measures

1. Dependabot configuration (`.github/dependabot.yml`) for npm and GitHub Actions ecosystems, enabling automatic version updates and security update PRs.
2. Continuous monitoring of global advisories via this repository and private tracking repos.
3. Guidance to enable repository-level protections.

## Automatic Security Measures for GitHub Environment

To stay secure with `git push` and the global environment:

- **Push Protection for Secrets**: Enable at repository level under Settings > Advanced Security > Secret Protection > Push protection. Blocks secrets before they reach the repo. Available free for public repositories; user-level push protection is enabled by default for public pushes.
- **gh secure CLI Extension** (from GitHub Security Lab): For public repositories, install with `gh extension install GitHubSecurityLab/gh-secure` then run `gh secure --yes` to automatically enable:
  - Branch protection on default branch (require PR + review, no force push)
  - Private vulnerability reporting
  - Secret scanning + push protection
  - Dependabot alerts and security updates
  - Code scanning with CodeQL default setup
- **Dependabot Security Updates**: Already configured here; enable alerts + security updates in repo settings for automatic PRs fixing vulnerable dependencies based on the Advisory Database.
- **Account Security**: Enforce 2FA / passkeys on all accounts with push access. Review and rotate any exposed credentials immediately.
- **GitHub Actions Hardening**: Pin actions to full commit SHAs (not tags), set least-privilege permissions, avoid `pull_request_target` with untrusted code, prefer OIDC over long-lived secrets.

## Next Steps

- Review and merge Dependabot security update PRs promptly.
- Apply patches for any critical packages in use (check dependency graphs).
- Monitor https://github.com/advisories regularly or via API.
- For private repositories, ensure Advanced Security / Secret Protection entitlements if required for full features.
- Run `gh secure status` on key public repos to audit current posture.

Stay secure by keeping dependencies updated, enabling automated protections, and reviewing advisories. Git push is protected by push protection and branch rules when configured.
