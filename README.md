# Global Security Advisory Monitoring and Measures

This repository implements automated security practices based on the GitHub Global Security Advisory Database.

## Recent Critical and High Severity Advisories (as of 2026-12-26)

### Critical
- **AbstractIntegratedModule** (GHSA-cj6c-8r52-wgg4 / CVE-2026-97386): Pickle loads pre-auth RCE. Fixed in 0.8.2+.
- **OpenAM XACML** (GHSA-f4gj-9m66-8rcx / CVE-2026-63468): RCE via policy import. Fixed in 16.1.2+.
- **OpenAM Groovy** (GHSA-5hgj-6j53-p729 / CVE-2026-62261): Sandbox escape. Fixed in 16.1.2+.
- **pnpm v12** (GHSA-jg5c-8mvg-5wph): Path traversal in global-virtual-store. Upgrade recommended.

### High
- **WsgiDAV** (GHSA-wm65-64rq-rh8r / CVE-2026-55560): Symlink escape. Fixed in 4.3.5+.
- **OpenClaw**: Multiple issues (credential override, FS race, cron RCE, etc.). Upgrade to 2026.8.1+.

## Implemented Measures

1. Dependabot configurations in key repositories for dependency scanning.
2. SECURITY.md policies.
3. Continuous monitoring via private tracking repository (global-security-advisories).
4. Guidance on enabling secret scanning, push protection, branch protection, and 2FA.

## Next Steps

- Review Dependabot alerts across repositories.
- Apply patches for critical packages if in use.
- Monitor https://github.com/advisories regularly.
- For public repos, consider `gh secure --yes` after installing the extension.

Stay secure by keeping dependencies updated and reviewing advisories.
