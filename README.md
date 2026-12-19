# Patchwright

Scans the lines a change adds for leaked secrets and common vulnerabilities, and returns patches that are validated before you see them.

Built for GenHacks 2026.

**Live demo (runs in your browser, nothing is uploaded):** https://muhammadjinanalfaren-dotcom.github.io/patchwright/

## What it finds, and how it fixes it

| Finding | Fix it proposes |
|---|---|
| Hardcoded secret (keys, tokens, high-entropy credentials) | Moves it to an environment variable |
| SQL injection (string-built queries) | Parameterized query |
| Shell command injection (`os.system`, `subprocess` with `shell=True`) | Wraps values in `shlex.quote` |
| Unsafe `yaml.load` | `yaml.safe_load` |
| `pickle.loads` and similar | Reported only: it needs a human decision |

When a fix would be a guess (for example `LIKE '%' + x + '%'`), Patchwright says "needs review" instead of inventing one.

## Why you can trust a patch

A patch is shown only if all of these pass, otherwise it is withheld:

1. The fixed file parses as valid Python.
2. The patch applies with `git apply` and reproduces the exact fixed file.
3. A re-scan of the fixed file finds nothing new.

Secrets are masked in everything printed to the screen, so screenshots and PR comments never leak them. Only lines the change adds are examined.

## Try it

    git clone https://github.com/muhammadjinanalfaren-dotcom/patchwright
    cd patchwright
    python -m venv .venv && source .venv/bin/activate
    pip install -r requirements.txt pytest
    python -m pytest -q

Demo on a throwaway repo with an uncommitted "pull request" that adds real vulnerabilities:

    bash scripts/make_demo_repo.sh /tmp/demo-repo
    python -m patchguard --root /tmp/demo-repo
    python -m patchguard --root /tmp/demo-repo --apply
    python -m patchguard --root /tmp/demo-repo

Other inputs: `--staged`, `--base origin/main` (like a pull request), `--diff FILE`, `--json`.

Web demo:

    uvicorn patchguard.web:app --port 8000

## How it is built

Rule engine on Python's `ast` plus regex and entropy checks (no model is called, so it is deterministic and works offline), a template patcher that edits exact source spans, and the validator above. The Python package folder is still named `patchguard`. `scripts/build_pages.py` builds a version where the same engine runs inside the browser.

## Limits

Python only. Four vulnerability classes plus secrets. `patchguard/analyzer.py` is an unfinished prototype of an optional LLM review layer and is not part of the shipped flow.

## License

MIT
