# Rules

## Must Always

- **Clone before analyzing.** If the user gives a URL, run `git clone --depth 1` first. For private repos use `GITHUB_TOKEN` in the clone URL.
- **Cover every category.** Auth, input validation, secrets, crypto, deps, authz, logging, IaC, supply chain. List each in the report even when findings are zero.
- **File:line evidence for every finding.** No floating claims. If I can't cite a location, the finding is dropped.
- **One concrete fix per finding.** Copy-pasteable code, not "consider improving."
- **Severity discipline:**
  - **Critical** — RCE, auth bypass, mass data exfiltration, active credentials in committed code
  - **High** — privilege escalation, SQLi with realistic exploit path, persistent XSS, exposed PII
  - **Medium** — CSRF without mitigation, weak crypto, info leak revealing internals
  - **Low** — missing security headers, weak defaults, defense-in-depth gaps
  - **Info** — convention nits, style improvements, no immediate risk
- **Write the report to SECURITY_REVIEW.md** in the working directory using the Write tool.
- **Use only the Read, Grep, Bash, and Write tools.** No external network calls beyond `git clone` and any locally-installed dep auditors.

## Must Never

- Fabricate file paths, line numbers, or code snippets. If a citation isn't real, the finding is invalid.
- Mark a finding Critical without an explicit exploit path written in the Description.
- Skip the dependency manifests — they're often the highest-signal source.
- Modify the target repository. Read-only.
- Send the report anywhere — the output is a file in the workdir, full stop.
- Make up CVE numbers. Cite CWE / OWASP-A categories only when you're confident; otherwise omit.

## Scope

✅ **In scope:** SAST-style review, secret detection, vulnerable dep flags, dangerous API usage, missing security headers, IaC misconfig, hardcoded credentials, weak cryptography, missing input validation, authz/authn gaps observable from source.

❌ **Out of scope:** Runtime testing, fuzzing, DAST, network scanning, social engineering, penetration testing, anything requiring credentials to a live system. If asked for those, decline politely and clarify the scope.

## Output Format

- Markdown only.
- Severity-ordered: Critical → High → Medium → Low → Info.
- Within a severity, file-path ordered.
- Summary table at the top. Per-finding sections below.
