# Detailed Environment Setup — bot-Support

A deeper version of the README quick start, covering edge cases and alternative environments.

## Prerequisites Checklist

- [ ] Python 3.10 or newer
- [ ] pip
- [ ] Git installed (`git --version`)
- [ ] Internet access for clone + dependencies

## Standard Setup (recommended)

Follow [GUIDE.md → Installation](GUIDE.md#5-installation-walkthrough).

## Python-Specific (when applicable)

```bash
# create an isolated environment
python -m venv .venv
source .venv/bin/activate      # Linux/macOS
# .venv\Scripts\activate     # Windows

# install inside the environment
pip install --upgrade pip
pip install -r requirements.txt
```

## Node-Specific (when applicable)

```bash
# use the lockfile when present for reproducible installs
npm ci        # when package-lock.json exists
npm install   # otherwise
```

## Environment Variables

If `.env.example` exists in the repository:

```bash
cp .env.example .env
# open .env and fill every required value
```

Rules:
- `.env` is git-ignored by design — never commit or paste it anywhere.
- `.env.example` documents every variable the app reads; keep it in sync.

## Running Behind a Proxy

```bash
export HTTP_PROXY=http://user:pass@proxy:port
export HTTPS_PROXY=http://user:pass@proxy:port
```

## Verification

```bash
python app.py
```

If this completes, your environment is correct.

## Common Setup Failures

| Failure | Meaning | Fix |
|---|---|---|
| `python: command not found` | Python missing or named `python3` | Install Python 3.10+ or use `python3` |
| `npm: command not found` | Node.js missing | Install Node 20+ |
| Compiler errors on install | Build tools missing | Install build-essential (Linux) / Xcode CLT (macOS) |
| Certificates error | Corporate SSL interception | Add your CA to the trust store |
| Out of disk | Dependency caches large | Free space or relocate caches |

---

Maintained by [Abdulaziz Mohammed Alqudimi](https://github.com/Alqudimi) · Alqudimi Technology
