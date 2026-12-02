# Troubleshooting — bot-Support

## Before You Start

1. **Read the actual error** — first and last lines carry most of the signal.
2. **Reproduce it** — find the smallest sequence that triggers it.
3. **Note your environment** — OS, runtime version, project commit (`git rev-parse --short HEAD`).

## General Problems

### Command not found
The tool is not installed or not on `PATH`.
```bash
which <command>        # where is it?
echo $PATH             # is the install dir listed?
```
Fix: reinstall per [SETUP.md](SETUP.md.md) — SETUP.md, then open a fresh shell.

### Permission denied
```bash
# prefer user-level installs; avoid blind sudo
```
Fix: use a virtual environment (Python) or user prefix (`npm --prefix`, `pip --user`).

### Dependency version conflicts
```bash
# Python: recreate the venv
rm -rf .venv && python -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt
# Node: clean install
rm -rf node_modules package-lock.json && npm install
```

### Port already in use
```bash
lsof -i :8000          # who holds the port?
kill <PID>             # stop it (or pick another port)
```

### Silent failure / nothing happens
- Wrong directory: `pwd` and `ls` to confirm.
- Wrong entry file: compare with the run command in [README.md](../README.md).
- Look for log files (`logs/`, `*.log`) and read the tail.

## Language-Specific

### Python
- **ModuleNotFoundError:** run inside the venv where dependencies are installed; check `pip list`.
- **SyntaxError on run:** the file needs the project's Python version (3.10+).

### Node
- **node_modules mismatch:** delete `node_modules` + lockfile, reinstall.
- **Engine warnings:** upgrade Node to 20+.

### PHP
- **Composer issues:** run `composer install` with matching PHP 8.2+; enable required extensions.

### Shell
- **Line-ending issues (CRLF):** `sed -i 's/\r$//' script.sh`.

## Still Stuck?

1. Search [existing issues](../../issues?q=) — your problem may be solved.
2. [Open a new issue](../../issues/new?template=bug_report.md) with:
   - exact commands, exact errors, environment details
3. Email: abodx1234freey@gmail.com (private matters / security → [SECURITY.md](../SECURITY.md) instead)

## أسئلة شائعة بالعربية — حل المشاكل

**س: يظهر لي `command not found`؟**
ج: الأداة غير مثبتة أو ليست على PATH. راجع [خطوات التثبيت](GUIDE_AR.md#5-خطوات-التثبيت) ثم أعد فتح الطرفية.

**س: خطأ صلاحيات `Permission denied`؟**
ج: استخدم بيئة افتراضية بدل `sudo`. راجع [SETUP.md](SETUP.md).

**س: المنفذ مستخدم؟**
ج: نفّذ `lsof -i :رقم-المنفذ` لمعرفة العملية، ثم أوقفها أو غيّر المنفذ.

**س: تعارض إصدارات الحزم؟**
ج: أعد إنشاء البيئة الافتراضية وثبّت الاعتماديات من جديد.

---

Maintained by [Abdulaziz Mohammed Alqudimi](https://github.com/Alqudimi) · Alqudimi Technology
