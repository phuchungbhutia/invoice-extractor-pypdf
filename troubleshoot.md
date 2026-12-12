# Troubleshooting — invoice-extractor-pypdf

Every problem hit while building/running invoice-extractor-pypdf, with cause and the fix that shipped (or, where marked OPEN, the known blocker that remains). Read this before debugging — most traps are environment-specific and repeat.

## 1. 1. Setup & environment
### 1.1 The committed `.gitignore` was a Markdown document, so ignore rules never applied
- **Problem:** `.gitignore` contained a fenced ```gitignore block with headings and backticks. Git read those lines literally (most matched nothing), so generated `invoice_data_*.csv` outputs and caches were not ignored despite the file's intent.
- **Cause:** The ignore template was pasted into `.gitignore` as documentation instead of as plain patterns.
- **Fix:** Replaced with a real pattern list: `__pycache__/`, `*.py[cod]`, venvs, `.vscode/`, and the generated `invoice_data_*.csv` outputs.

## 2. 2. Dependencies
### 2.1 `ModuleNotFoundError: No module named 'PyPDF2'` on a fresh clone
- **Problem:** The README said `pip install PyPDF2`, but no manifest existed, so a fresh clone could not run without tribal knowledge.
- **Cause:** Missing `requirements.txt` even though `pypdf.py` imports `PyPDF2.PdfReader`.
- **Fix:** Added `requirements.txt` with `PyPDF2>=3.0.0`; CI and the fresh-clone check install from it.

## 3. 7. Publishing & repo
### 7.1 Placeholder license (`[You can copy full MIT license text from here: ...]`) and dead workflow badge
- **Problem:** GitHub showed the license as 'Other' and the README's workflow-status badge pointed at a nonexistent 'Update Prompt Indexes' workflow.
- **Cause:** Unfinished template text in `LICENSE.txt`; badge copied from another repo's README.
- **Fix:** Committed the complete standard MIT text as `LICENSE` (`Copyright (c) 2026 phuchungbhutia`) and removed the dead badge; CI badge now reflects the real `lint.yml`.

### 7.2 Wrong active `gh` account on a multi-account machine
- **Problem:** `gh auth status` showed the owner account `phuchungbhutia` with `Active account: false` (another account was active), so pushes could have gone to the wrong identity or failed with 403.
- **Cause:** This machine has more than one logged-in GitHub account; `gh` only uses the active one.
- **Fix:** `gh auth switch --user phuchungbhutia`, then confirm with `gh auth status` (owner = Active: true) and `gh api user --jq .login` before any push.

## 4. 4. Runtime
### 4.1 Non-deterministic row order across machines
- **Problem:** `os.listdir()` order is filesystem-dependent, so the same folder could produce CSV rows in a different order on another machine, making diffs noisy.
- **Cause:** Unsorted directory listing in `process_multiple_pdfs()`.
- **Fix:** Files are now processed in `sorted(os.listdir(...))` order.

---
*Last updated 2026-12-12 alongside the repository audit/fix pass (manifests, license, CI lint, templated README, fresh-clone verification). Add an entry whenever a problem costs more than 15 minutes to diagnose.*
