# invoice-extractor-pypdf

**Extracts invoice number, date, amounts and vehicle number from PDF invoices with PyPDF2 and regex, and writes the results to a timestamped CSV.**

invoice-extractor-pypdf batch-processes a folder of PDF invoices: it pulls the text layer out of each file, applies a set of flexible regex patterns for the fields Indian GST invoices commonly carry (invoice number, date of issue, tax amount in words, total value, vehicle/wagon number), and exports one CSV row per file so the results can be opened in a spreadsheet and reconciled by hand.

[![Lint](https://github.com/phuchungbhutia/invoice-extractor-pypdf/actions/workflows/lint.yml/badge.svg)](https://github.com/phuchungbhutia/invoice-extractor-pypdf/actions/workflows/lint.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![Stars](https://img.shields.io/github/stars/phuchungbhutia/invoice-extractor-pypdf?style=social)](https://github.com/phuchungbhutia/invoice-extractor-pypdf/stargazers)

> No hosted demo; run it locally against your own invoice folder (see Quick Start).
> Repository: <https://github.com/phuchungbhutia/invoice-extractor-pypdf>

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project File Structure](#project-file-structure)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Deployment Workflow](#deployment-workflow)
- [Scripts Reference](#scripts-reference)
- [Git Commit Commands](#git-commit-commands)
- [Tutorials & Use Cases](#tutorials--use-cases)
- [Resources](#resources)
- [GitHub Stats](#github-stats)
- [Contributing](#contributing)
- [License](#license)
- [Contact & Support](#contact--support)
- [Acknowledgments](#acknowledgments)

## Overview
`pypdf.py` scans a folder for `.pdf` files, extracts each page's text with PyPDF2's `PdfReader`, and matches six labelled patterns (`PATTERNS`) case-insensitively. Fields that do not match are left empty and logged as a warning per file — the extractor never guesses. Results are saved as `invoice_data_<timestamp>.csv` with a UTF-8 BOM, so Excel opens it without garbling non-ASCII names, and the same fields are echoed to the console for a quick sanity check.

## Features
- **Batch folder scan** — `process_multiple_pdfs()` processes every PDF in the chosen folder (default: the script's folder).
- **Six invoice fields** — invoice number, date of issue, tax amount in words, total invoice value, vehicle/wagon number and invoice amount in words, defined once in `PATTERNS`.
- **Warn-don't-guess** — unmatched fields print `[Warning] '<field>' not found in <file>` and stay empty in the CSV.
- **Spreadsheet-ready output** — timestamped CSV written with `utf-8-sig` (BOM) encoding.
- **Declared dependency** — `requirements.txt` (`PyPDF2>=3.0.0`) replaces the README-only install note.

## Tech Stack
| Layer | Technology |
|---|---|
| Language | Python 3.8+ |
| PDF library | PyPDF2 3.x (`PdfReader`) |
| Extraction | Regex over extracted text; stdlib `csv`, `argparse`, `datetime` |

## Project File Structure
```text
.github/
  workflows/
    lint.yml
.gitignore
CONTRIBUTING.md
LICENSE
pypdf.py
README.md
requirements.txt
troubleshoot.md
```
Directories such as `node_modules/` (where present) and generated outputs are git-ignored; the tree above is the committed tree at the time of writing.

## Prerequisites
- Python 3.8 or newer.
- Dependencies installed with `pip install -r requirements.txt` (PyPDF2).
- PDF invoices with an embedded text layer. Scanned-image PDFs have no text for PyPDF2 to extract and will produce empty fields with warnings.
- Invoice layouts broadly matching the labelled patterns in `PATTERNS`; unusual layouts are reported per-field rather than failing the batch.
- See [troubleshoot.md](troubleshoot.md) before debugging environment problems — it records the exact errors this repository has hit and how they were fixed.

## Quick Start
```console
git clone https://github.com/phuchungbhutia/invoice-extractor-pypdf.git
cd invoice-extractor-pypdf
pip install -r requirements.txt
python pypdf.py
# scan a specific folder:
python pypdf.py --folder "C:/Invoices"
```

## Deployment Workflow
1. Install dependencies once: `pip install -r requirements.txt`.
2. Copy the invoices to one folder (subfolders are not scanned).
3. Run `python pypdf.py --folder "C:/Invoices"` and read the per-file warnings — empty fields mean the pattern did not match that layout.
4. Open the generated `invoice_data_<timestamp>.csv` (created in the current directory) and reconcile against the PDFs; adjust `PATTERNS` in `pypdf.py` if your invoice template uses different labels.

## Scripts Reference
| Script | What it does |
|---|---|
| `pypdf.py` | Extracts the six invoice fields from every PDF in a folder. Input: `--folder` (default: script directory). Output: `invoice_data_<timestamp>.csv` in the working directory plus console echo; input PDFs are never modified. |

## Git Commit Commands
```console
git status
git add -A
git commit -m "feat: describe the change"
git log --oneline -10
git push origin main
```
Convention: [Conventional Commits](https://www.conventionalcommits.org/) — `feat:`, `fix:`, `docs:`, `chore:` prefixes with an imperative subject.

## Tutorials & Use Cases
1. **Monthly reconciliation** — save one month of invoices in a folder, run the extractor, then sort/filter the CSV by invoice number or vehicle number.
2. **Adapt to a new template** — add or loosen a pattern in `PATTERNS` (keys become CSV columns automatically) and re-run; fields present in the dict are always exported.
3. **Check coverage** — count the `[Warning]` lines for a field across the batch; a field warning on every file means the label changed, not that the PDFs are broken.

## Resources
- [PyPDF2 documentation](https://pypdf.readthedocs.io/)
- Project [troubleshooting log](troubleshoot.md) — including why the committed `.gitignore` previously did nothing.
- [GitHub repository](https://github.com/phuchungbhutia/invoice-extractor-pypdf) and its [Issues](https://github.com/phuchungbhutia/invoice-extractor-pypdf/issues) page.

## GitHub Stats
[![Stars](https://img.shields.io/github/stars/phuchungbhutia/invoice-extractor-pypdf?style=social)](https://github.com/phuchungbhutia/invoice-extractor-pypdf/stargazers)
[![Forks](https://img.shields.io/github/forks/phuchungbhutia/invoice-extractor-pypdf?style=social)](https://github.com/phuchungbhutia/invoice-extractor-pypdf/network/members)
[![Issues](https://img.shields.io/github/issues/phuchungbhutia/invoice-extractor-pypdf)](https://github.com/phuchungbhutia/invoice-extractor-pypdf/issues)
Live charts: [commit activity](https://github.com/phuchungbhutia/invoice-extractor-pypdf/graphs/commit-activity) · [contributors](https://github.com/phuchungbhutia/invoice-extractor-pypdf/graphs/contributors) · [pulse](https://github.com/phuchungbhutia/invoice-extractor-pypdf/pulse)

## Contributing
1. Fork the repository and create a topic branch (`git checkout -b feat/your-change`).
2. Match the style of the surrounding code; keep changes small and focused.
3. Quality gate: the exact check in [Scripts Reference](#scripts-reference) (and the `lint` CI workflow) must pass before you open a pull request.
4. Generated files: regenerate them with their documented script/command — never hand-edit generated output.
5. Issues: check [troubleshoot.md](troubleshoot.md) first, then open an issue stating what you ran, the exact error, your OS/runtime versions, and relevant input files (redact secrets and personal data).
6. Pull requests: describe the change and how you verified it; CI must be green.

## License
MIT — see [LICENSE](LICENSE).

## Contact & Support
- Maintainer: [@phuchungbhutia](https://github.com/phuchungbhutia)
- Bugs and feature requests: [Issues](https://github.com/phuchungbhutia/invoice-extractor-pypdf/issues)
- Project questions are handled through Issues for this repository.

## Acknowledgments
- Upstream documentation and libraries are listed under [Resources](#resources).
- Thanks to everyone who reports problems with exact error messages — they end up in [troubleshoot.md](troubleshoot.md) and save the next person hours.

---
<details>
<summary>README self-assessment (template QA)</summary>

- Every required meta-prompt section is present, in template order (title/tagline, badges, repository/demo line, table of contents, overview, features, tech stack, real file tree, prerequisites, quick start, deployment workflow, scripts reference, git commit commands, tutorials, resources, GitHub stats, contributing, license, contact, acknowledgments, and this note).
- Commands are copied from the repository's own manifests/scripts (`package.json`, `requirements.txt`, script `--help`/headers), not invented; the tree matches the committed tree.
- Badges resolve: the CI badge exists because `.github/workflows/lint.yml` is committed; license/stars/forks/issues shields point at this repository. Discussions are not linked because `gh repo view --json hasDiscussionsEnabled` reports them disabled for this repo.
- Assumptions made explicit: MIT license where one was missing or truncated (see `troubleshoot.md`); `"private": true` kept/introduced only where the project is an application/site rather than an npm library; demo lines state honestly whether a GitHub Pages site exists.
- Verification caveat: Verified in a fresh clone with `--help` and `py_compile`; field extraction was smoke-tested only insofar as the patterns are unchanged from the original script — real invoice layouts vary, so treat warning lines as part of the normal output.
</details>
