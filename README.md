# security-agent

A [gitagent](https://github.com/open-gitagent/gitagent)-format AI security code reviewer. Point it at a public or private GitHub repo, get back a markdown report with severity-rated findings, file:line citations, CWE/OWASP tags, and concrete fixes.

## Run

```bash
# Public repo, no auth needed
npx @open-gitagent/gitagent run \
  -r https://github.com/shreyas-lyzr/security-agent \
  --message "Audit https://github.com/<owner>/<repo>"
```

```bash
# Private repo — supply a GitHub Personal Access Token via env
GITHUB_TOKEN=ghp_xxx npx @open-gitagent/gitagent run \
  -r https://github.com/shreyas-lyzr/security-agent \
  --message "Audit https://github.com/<owner>/<private-repo>"
```

```bash
# Or via ComputerAgent SDK (TypeScript)
import { runTask, LocalSubstrate } from "computeragent";

const result = await runTask({
  source: { type: "git", url: "github.com/shreyas-lyzr/security-agent" },
  harness: "claude-agent-sdk",
  envs: {
    ANTHROPIC_API_KEY: process.env.ANTHROPIC_API_KEY!,
    GITHUB_TOKEN: process.env.GITHUB_TOKEN ?? "",
  },
  runtime: new LocalSubstrate(),
  message: "Audit https://github.com/owner/repo",
});
```

The agent writes `SECURITY_REVIEW.md` to its working directory. Pull it via the harness FS API:

```
GET <harness>/v1/sessions/<sessionId>/fs/file?path=SECURITY_REVIEW.md
```

## What it scans

Nine categories, every category covered on every run (zero-finding categories are explicitly listed too — so you know it didn't just miss them):

1. Authentication & Session Management
2. Input Validation & Injection (SQLi, XSS, command injection, SSRF, path traversal)
3. Secrets & Credentials (committed keys, history scan)
4. Cryptography (weak hashing, weak modes, custom crypto)
5. Dependency Vulnerabilities (package manifests + native scanners if installed)
6. Access Control & Authorization (IDOR, BOLA, missing authz)
7. Logging, Errors & Information Leaks
8. Infrastructure as Code & Deployment (Dockerfile, Terraform, k8s)
9. Supply Chain & Build (unpinned CI actions, untrusted base images)

## Severity rubric

| Severity | Meaning |
|---|---|
| **Critical** | Demonstrable RCE / auth bypass / mass exfiltration. OR active credential currently in HEAD. |
| **High** | Realistic exploit, limited preconditions. |
| **Medium** | CSRF without mitigation, weak crypto, info leak. |
| **Low** | Missing headers, weak defaults, defense-in-depth gaps. |
| **Info** | Convention nits — no immediate risk. |

Every Critical finding ships with an explicit exploit path. No inflation.

## Output

A single `SECURITY_REVIEW.md` with:

- Summary table (severity → count)
- One-line headline naming the top concerns
- Per-finding sections — severity-ordered, then file-ordered:
  - File:line
  - CWE / OWASP tags (when confident)
  - Description + exploit path
  - Code evidence (real snippet from the repo)
  - Copy-pasteable fix
- Audit trail — every category listed even with zero findings

## Scope

✅ In scope: SAST-style review, secret detection, dep flags, dangerous API usage, IaC misconfig, weak crypto.

❌ Out of scope: runtime testing, DAST, fuzzing, network scanning, penetration testing.

## Built with

[gitagent](https://github.com/open-gitagent/gitagent) — git-native, framework-agnostic open standard for AI agents.

## License

MIT
