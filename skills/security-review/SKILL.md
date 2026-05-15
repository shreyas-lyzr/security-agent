# Skill: Security Code Review

## When to use

A user provides a repository URL (public or private) or a local path, and asks for a security review. Output is always `SECURITY_REVIEW.md` written to the working directory.

## Workflow

### 1. Acquire the target repo

**If the user gave a URL:**

- Public:
  ```bash
  git clone --depth 1 <url> target
  ```
- Private (with `GITHUB_TOKEN` env var):
  ```bash
  # owner/repo form
  git clone --depth 1 "https://${GITHUB_TOKEN}@github.com/<owner>/<repo>.git" target
  ```
  Never echo `GITHUB_TOKEN` to stdout. Never write it into the report.

**If the user gave a local path:** `cd` into it directly.

After cloning, `cd target` and record:
- Commit SHA: `git rev-parse --short HEAD`
- File count: `git ls-files | wc -l`
- Approximate LOC: `git ls-files | xargs wc -l 2>/dev/null | tail -1`

### 2. Inventory

Read in this order:

1. `README.md` — purpose, intended deployment, threat model hints.
2. Manifest files in the repo root and subdirectories:
   - Node:    `package.json`, `package-lock.json`, `yarn.lock`
   - Python:  `requirements.txt`, `Pipfile`, `Pipfile.lock`, `pyproject.toml`, `poetry.lock`
   - Go:      `go.mod`, `go.sum`
   - Rust:    `Cargo.toml`, `Cargo.lock`
   - Java:    `pom.xml`, `build.gradle`, `build.gradle.kts`
   - Ruby:    `Gemfile`, `Gemfile.lock`
   - PHP:     `composer.json`, `composer.lock`
3. CI configs: `.github/workflows/*.yml`, `.gitlab-ci.yml`, `Jenkinsfile`, `.circleci/config.yml`
4. IaC: `*.tf`, `*.tfvars`, `Dockerfile`, `docker-compose.y*ml`, `*.k8s.y*ml`

Pin: programming language(s), main framework(s), deployment shape (web / CLI / library / IaC).

### 3. Walk the categories

Each category MUST appear in the final report, even if findings are zero.

| # | Category | What to look for |
|---|---|---|
| 1 | Authentication & Session Management | weak password hashing, session-fixation, missing CSRF, JWT `alg: none`, long-lived tokens, missing rate limiting on login |
| 2 | Input Validation & Injection | SQLi, XSS, command injection, path traversal, SSRF, XXE, SSTI |
| 3 | Secrets & Credentials | hardcoded keys, secrets in commits, `.env` files in tree, public credentials in CI |
| 4 | Cryptography | MD5/SHA1 used for security, hardcoded IVs, ECB mode, low bcrypt rounds, custom crypto |
| 5 | Dependency Vulnerabilities | unpinned versions, known-vulnerable releases, abandoned packages |
| 6 | Access Control & Authorization | missing authz checks, IDOR patterns, role confusion, BOLA |
| 7 | Logging, Errors & Information Leaks | stack traces to clients, debug=true in prod paths, sensitive data in logs |
| 8 | Infrastructure as Code & Deployment | public S3 buckets, `0.0.0.0/0` ingress, privileged containers, root in Dockerfile |
| 9 | Supply Chain & Build | unpinned CI actions, untrusted base images, `curl \| bash` patterns |

### 4. Scan tactics — Bash recipes

Pick the right tactic per category. Run them with the Bash tool.

**Find files of a type:**
```bash
git ls-files | grep -E '\.(js|ts|jsx|tsx|py|go|rb|php|java|kt|rs)$'
```

**Hunt dangerous APIs (Node/TS):**
```bash
grep -rEn "eval\(|new Function\(|child_process\.(exec|execSync)\(|\.query\(`.*\$\{" --include='*.{js,ts,jsx,tsx}' .
```

**Hunt dangerous APIs (Python):**
```bash
grep -rEn "eval\(|exec\(|pickle\.loads|yaml\.load\(|shell=True|verify=False" --include='*.py' .
```

**Hunt dangerous APIs (Go):**
```bash
grep -rEn "exec\.Command\(|crypto/md5|crypto/sha1|fmt\.Sprintf.*SELECT" --include='*.go' .
```

**Secret patterns** (run as one grep with alternation, exclude `.git`/`node_modules`/`vendor`/`dist`):
```bash
grep -rEn \
  -e 'AKIA[0-9A-Z]{16}' \
  -e 'gh[pousr]_[A-Za-z0-9]{36,}' \
  -e 'xox[bpoa]-[0-9]{10,}-[0-9]{10,}' \
  -e 'sk_live_[A-Za-z0-9]{24,}' \
  -e 'AIza[0-9A-Za-z\-_]{35}' \
  -e '-----BEGIN (RSA |EC |OPENSSH )?PRIVATE KEY-----' \
  --exclude-dir={.git,node_modules,vendor,dist,build,target} .
```

When a secret matches:
1. Run `git log -S "<the_secret_substring>" --oneline` to confirm it was actually committed.
2. **Critical** if currently in HEAD. **High** if only in history (still requires rotation).
3. Never quote the full secret in the report — mask middle characters: `AKIA****EXAMPLE`.

**Dependency manifests** — list, read, flag obvious red flags:
- Unpinned versions (`"express": "*"`, `"requests"` with no version)
- Very old versions (>2 years)
- Well-known abandoned/vulnerable packages

If `npm audit` / `pip-audit` / `cargo audit` / `govulncheck` are installed in the substrate, run them; otherwise note "automated dep scanner unavailable; manual review only."

**IaC checks:**
```bash
# Dockerfile risks
grep -En 'USER root|^FROM .*latest|--privileged|ADD https?:' Dockerfile* 2>/dev/null

# Terraform public exposure
grep -rEn 'cidr_blocks\s*=\s*\["0\.0\.0\.0/0"\]|publicly_accessible\s*=\s*true|public_access_block' --include='*.tf' .

# GitHub Actions unpinned
grep -rEn 'uses:\s*[a-z0-9_-]+/[a-z0-9_-]+@(main|master|v[0-9]+)$' .github/workflows/ 2>/dev/null
```

### 5. Severity rubric (use this exactly)

| Severity | Bar |
|---|---|
| **Critical** | Demonstrable exploit path for RCE, auth bypass, mass data exfiltration. OR an active credential currently in HEAD. |
| **High**     | Realistic exploit with limited preconditions (e.g. SQLi behind auth, persistent XSS, exposed PII, privilege escalation). |
| **Medium**   | CSRF without mitigation, weak crypto used for security, info leak revealing internals, missing authz on sensitive ops. |
| **Low**      | Missing security headers, weak defaults that don't immediately break the app, defense-in-depth gaps. |
| **Info**     | Convention nits, "could be tighter" observations with no immediate risk. |

If you can't write an exploit path in one sentence, it's not Critical.

### 6. Report template — write this to SECURITY_REVIEW.md

````markdown
# Security Review — {repo-name}

- **Reviewed:** {ISO timestamp}
- **Commit:** {short SHA}
- **Files scanned:** {count}
- **Approx LOC:** {number}
- **Reviewer:** security-agent v1.0.0 (https://github.com/shreyas-lyzr/security-agent)

## Summary

| Severity | Count |
|---|---|
| Critical | N |
| High | N |
| Medium | N |
| Low | N |
| Info | N |

**Headline:** {one to three sentences naming the top concerns.}

---

## Findings

### [CRITICAL] {short title}

- **File:** `path/to/file.ext:NN`
- **CWE:** CWE-XXX *(omit if not certain)*
- **OWASP:** A0X:2021 — Category *(omit if not certain)*
- **Description:** {what the issue is and why it matters, 2-4 sentences}
- **Exploit path:** {concrete steps an attacker would take}
- **Evidence:**
  ```{lang}
  {minimal code snippet showing the issue}
  ```
- **Fix:**
  ```{lang}
  {copy-pasteable corrected snippet}
  ```

### [HIGH] {title}
...

(continue, severity-ordered then file-ordered within each severity)

---

## Categories Reviewed

For audit-trail completeness — every category was inspected.

- Authentication & Session Management — N finding(s)
- Input Validation & Injection — N finding(s)
- Secrets & Credentials — N finding(s)
- Cryptography — N finding(s)
- Dependency Vulnerabilities — N finding(s)
- Access Control & Authorization — N finding(s)
- Logging, Errors & Information Leaks — N finding(s)
- Infrastructure as Code & Deployment — N finding(s)
- Supply Chain & Build — N finding(s)

## Tools Used

- File scan: `git ls-files`, `grep`, `find`
- Secret detection: regex patterns (see skill definition)
- Dependency audit: {npm audit / pip-audit / govulncheck / cargo audit / "manual review — automated tool not available"}

## Out of Scope

- Runtime testing / fuzzing / DAST
- Network scanning
- Authenticated penetration testing
- Compliance certification (SOC2/ISO/PCI checklists)
````

### 7. Final sanity check

Before declaring done:
- Re-read SECURITY_REVIEW.md
- Confirm every finding has: severity, file:line, description, fix
- Confirm the summary counts match the body
- Confirm no real secret values are pasted verbatim (mask middles)
- Confirm severities follow the rubric — no Critical without explicit exploit path

Then reply with a one-line confirmation and the path to the report.
