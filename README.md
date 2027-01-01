<p align="center">
  <a href="https://ag.tavardt.com/">
    <img src="https://ag.tavardt.com/assets/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# Exposed Files & CISA & US Breach Laws Auditor

[![CI](https://github.com/TAVARDT-USA/exposed-files-cisa-breach-auditor/actions/workflows/ci.yml/badge.svg)](https://github.com/TAVARDT-USA/exposed-files-cisa-breach-auditor/actions/workflows/ci.yml)
[![TAVARDT Web Diagnostics](https://img.shields.io/badge/TAVARDT-Web%20Diagnostics-1e00ff.svg)](https://tools.tavardt.com/exposed-files-scanner/)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

CISA attack-surface hygiene and US federal/state data breach notification readiness (CCPA/CPRA, SEC cyber disclosure, and state AG breach statutes).

***

## 1. Critical Routes & Soft-404 False-Positive Filtering

Unlike naive scanners that only check HTTP 200, this auditor validates content signatures (`.env`, `.git/HEAD`, `.sql`, `.json`, `.aws/credentials`) and discards HTML soft-404 pages.

***

## 2. Quick Start (Zero-Dependency CLI)

```bash
python scanner.py https://your-site.com
python scanner.py https://your-site.com --markdown --strict
```

```text
============================================================================
  TAVARDT: Exposed Files & CISA & US Breach Laws Auditor
============================================================================
  Target: https://your-site.com
  Score:  [####################] 100/100 (Grade A+)
  Status: SECURE (>= 80)
============================================================================
```

***

## 3. GitHub Actions Automation (CI/CD)

```yaml
name: Exposed Files Audit
on: [push, pull_request]

jobs:
  exposed-files:
    runs-on: ubuntu-latest
    steps:
      - uses: TAVARDT-USA/exposed-files-cisa-breach-auditor@v1
        with:
          target: https://your-site.com
          strict: "true"
          format: "markdown"
```

***

## 4. Automated Tests

```bash
python -m unittest discover -s tests -p "test_*.py" -v
```

***

## 5. Frequently Asked Questions (Legal & Technical FAQ)

### 1. How does this prevent reportable incidents under US state and federal breach laws?

Exposing `.env` secrets, `.aws/credentials`, or `.sql` dumps frequently triggers mandatory breach notifications under state laws and CCPA/CPRA. Catching exposures in CI/CD prevents unauthorized data access before launch.

### 2. How does it avoid false positives on SPAs returning HTTP 200 for unknown routes?

It inspects `Content-Type` and file-specific signatures (`ref:` for `.git/HEAD`, `KEY=VALUE` for `.env`, SQL keywords for `.sql`, valid JSON for `config.json`), discarding HTML soft-404 responses.

### 3. What should we do if `.aws/credentials` or `.env` is flagged?

Remove public access immediately, block dotfile paths at your web server or WAF, and rotate every exposed API key, database password, and IAM secret.

### 4. Does this fail CI/CD builds automatically on exposure?

Yes. Set `strict: "true"` in the GitHub Action or pass `--strict` to `scanner.py` to exit with code 1 whenever any exposed file is confirmed.

### 5. Is this safe to run against staging and production URLs?

Yes. It performs read-only HTTP GET checks on 12 well-known misconfiguration paths without fuzzing or destructive payloads.

***

## Useful Links

* **Free Web Scanner:** https://tools.tavardt.com/exposed-files-scanner/
* **Corporate Portal:** https://ag.tavardt.com/
* **Technical Contact:** https://ag.tavardt.com/contact/

***

## License

Distributed under the MIT License. See [LICENSE](LICENSE).

© 2027 TAVARDT. All rights reserved.
