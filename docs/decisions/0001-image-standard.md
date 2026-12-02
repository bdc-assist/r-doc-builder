# 0001: Adopting the bdc-assist image standard

Dec 2, 2026. Step 5 (templates) of `bdc-assist/ci` `STANDARD.md`. Packaging and CI, plus lockfile-only security upgrades; no application code changed. Same packaging as bdc-doc-builder (bdc-assist/bdc-doc-builder#11).

| Choice | Why |
| --- | --- |
| CI builds and scans the image but **never pushes** (`push: false`); the caller still grants `packages: write` and `id-token: write`. | Spec: templates don't deploy, but a repo made from one starts compliant. `build-image.yml` requests those permissions, and a caller can't grant less than a called job asks for. |
| Default `CMD` is `python -m r_doc_builder.ingest --help`; `HOME=/tmp`, `REPOS_DIR=/tmp/repos/`, `PREPROC_DATA_DIR=/tmp/data/`. | A job image's default prints the CLI help; read-only root, so clones, `.pkl` files and caches go under `/tmp`. |
| `.trivyignore.yaml` ignores secret findings under yt-dlp's `extractor/` folder (`aws-access-key-id`, `jwt-token`), expiring 2027-06-01. | yt-dlp embeds public API client keys for the sites it reads; team decision on bdc-assist/bdc-doc-builder#11. Read by ci v1.1.0. |
| Lockfile upgrades: `certifi` → 2026.11.20, `pypdf` 6.18.1 → 6.21.4, `soupsieve` 2.9.2 → 4.1.4, `urllib3` 2.7.0 → 2.8.0. | Trivy: `certifi` had a fixable CRITICAL (fails the build); the others had fixable HIGHs. `pypdf` held to 6.x; the CSS selectors in `sources.py` match bdc-doc-builder's, verified under soupsieve 4.1.4. Self-checks pass. |
| `git` is not installed. | Same open batch-job-contract item as bdc-assist/bdc-doc-builder#10. |
| Ruff findings ignored per file; `.gitignore` whitelists `.dockerignore`, `.trivyignore.yaml` and `.github`. | Pre-existing findings (ruff 0.17 defaults); the `/.*` rule would hide those files. |
