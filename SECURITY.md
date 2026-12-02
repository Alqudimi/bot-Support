# Security Policy — bot-Support

## 🛡️ Supported Versions

| Version | Supported |
|---------|-----------|
| main branch | ✅ Yes |
| tagged releases | ✅ Yes |
| anything else | ❌ No |

## 📢 Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

Instead, report them privately:

1. Use [GitHub security advisories](../../security/advisories/new), **or**
2. Email: **abodx1234freey@gmail.com** with the details below.

Please include:

- Type of issue (e.g. injection, XSS, CSRF, privilege escalation, data exposure)
- Full paths of source files related to the issue
- Location of the affected source code (tag/branch/commit or file+line)
- Step-by-step instructions to reproduce
- Proof-of-concept or exploit code (if possible)
- Impact assessment, including how an attacker might exploit it

You should receive a response within 72 hours.

## ⏱️ Response Process

1. **Acknowledgment** — we confirm receipt within 72 hours.
2. **Triage** — we assess severity and assign a fix owner.
3. **Fix** — a patch is developed and tested.
4. **Disclosure** — after the fix ships, we credit the reporter (unless they prefer to stay anonymous).

## ✅ What We Consider Security Issues

- Remote code execution
- Authentication/authorization bypasses
- Injection flaws (SQL, command, XSS)
- Sensitive data exposure
- Broken access control
- Unsafe defaults that expose users

## ❌ What We Do NOT Consider Security Issues

- Vulnerabilities in unmaintained dependencies you installed yourself (report to upstream, then we will bump)
- Theoretical issues requiring unrealistic preconditions
- Spam, rate-limiting, or availability concerns on public endpoints
- Issues in forks or modified copies of this project

## 🔒 Best Practices for Users

- Keep your dependencies updated.
- Never commit secrets, tokens, or `.env` files. Use the provided `.env.example` as a template.
- Run untrusted code (if this project executes any) inside sandboxes or containers.
- Review changes before pulling from third-party forks.

---

Maintained by [Abdulaziz Mohammed Alqudimi](https://github.com/Alqudimi) · Alqudimi Technology
