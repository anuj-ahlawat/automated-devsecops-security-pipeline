# Automated DevSecOps CI/CD Security Pipeline

An entry-level DevSecOps project that integrates automated security scanning into a GitHub Actions workflow. The pipeline runs security checks against an intentionally vulnerable OWASP Juice Shop application and uploads machine-readable reports as workflow artifacts.

## Project objective

The goal is to demonstrate how security checks can be added to a CI/CD workflow so that developers receive early feedback about:

- Hardcoded secrets and exposed credentials
- Common source-code security issues
- Vulnerable application dependencies
- Insecure infrastructure and Docker configuration
- Vulnerabilities in the built container image

## Tools used

| Tool | Purpose |
|---|---|
| GitHub Actions | Automates scans on pushes and pull requests |
| TruffleHog | Scans Git history for exposed secrets |
| Semgrep | Static Application Security Testing (SAST) |
| Trivy | Dependency, configuration, and container-image scanning |
| Docker | Builds the application container image |

## Pipeline workflow

The workflow is defined in `.github/workflows/devsecops-security.yml`.

```mermaid
flowchart TD
    A[Push to master / Pull Request] --> B[GitHub Actions]
    B --> C[Checkout repository]
    C --> D[Semgrep SAST]
    D --> E[TruffleHog secret scan]
    E --> F[Trivy filesystem scan]
    F --> G[Trivy configuration scan]
    G --> H[Build Docker image]
    H --> I[Trivy image scan]
    I --> J[Upload JSON reports]
```

### What each scan does

1. **Semgrep SAST** — checks source code using the OWASP Top 10 ruleset and a custom JavaScript rule that detects `eval()` usage.
2. **TruffleHog** — scans repository Git history for potential secrets.
3. **Trivy filesystem scan** — checks dependencies for known vulnerabilities, focusing on HIGH and CRITICAL severity.
4. **Trivy configuration scan** — checks supported configuration files, including Terraform and Dockerfiles, for misconfigurations.
5. **Docker build** — builds the Juice Shop container image.
6. **Trivy image scan** — scans the built image for HIGH and CRITICAL vulnerabilities.
7. **Artifact upload** — uploads the generated JSON reports to the GitHub Actions run.

## Scan results

The following results are from one successful GitHub Actions run on **4 December 2026**. OWASP Juice Shop is intentionally vulnerable, so these findings are expected to include issues already present in the upstream application and its sample infrastructure.

| Scanner | Findings in the uploaded report |
|---|---:|
| Semgrep | 52 matches (17 ERROR, 35 WARNING) |
| Trivy filesystem | 61 vulnerabilities (51 HIGH, 10 CRITICAL) |
| Trivy configuration | 42 misconfigurations (22 HIGH, 20 CRITICAL) |
| Trivy image | 59 vulnerabilities (49 HIGH, 10 CRITICAL) |

**Important:** These are scanner findings, not proof that all findings are exploitable. The same underlying issue can appear in more than one scan. Findings in this intentionally vulnerable fork should not be described as vulnerabilities introduced by this project.

The TruffleHog step completed successfully in the workflow, but its detailed output was not included in the downloaded JSON artifact bundle, so no finding count is claimed here.

## GitHub Actions reports

After a workflow run:

1. Open the repository's **Actions** tab.
2. Select the `DevSecOps Security Pipeline` run.
3. Open the run summary.
4. Download the `devsecops-security-reports` artifact.
5. Extract the ZIP file to inspect the JSON reports.

The report files include:

- `semgrep-report.json`
- `trivy-fs-report.json`
- `trivy-config-report.json`
- `trivy-image-report.json`

Generated local reports are excluded from Git using `.gitignore`. CI-generated reports are uploaded as workflow artifacts instead.

## Run locally

### Prerequisites

- Git
- Python and pip
- Semgrep
- TruffleHog
- Trivy
- Docker Desktop

### Example commands

Run from the repository root.

**Semgrep**

```bash
semgrep scan \
  --config p/owasp-top-ten \
  --config security/semgrep-rules/custom-security.yml \
  .
```

**TruffleHog**

```bash
trufflehog git file://. --results=verified,unknown
```

**Trivy dependency scan**

```bash
trivy fs . --scanners vuln --severity HIGH,CRITICAL
```

**Trivy configuration scan**

```bash
trivy config . --severity HIGH,CRITICAL
```

**Build and scan the Docker image**

```bash
docker build -t devsecops-juice-shop:local .
trivy image --severity HIGH,CRITICAL devsecops-juice-shop:local
```

> Run secret scans responsibly. Do not publish raw credentials or commit generated secret-scan reports that may contain sensitive values. The upstream Juice Shop Git history may contain historical test credentials; do not use them.

## Security gate and current limitations

- The Semgrep workflow step is configured to compare against a baseline commit when one is available and use `--error` for newly introduced findings.
- Trivy scans currently use `exit-code: "0"`. They generate reports but do **not** fail the workflow based on vulnerability severity.
- A successful workflow run confirms that the configured steps completed. It does not, by itself, prove that every scanner finding blocks a pull request.
- The workflow has been tested on a push to the `master` branch. Pull-request behaviour should be verified with a test PR before claiming that all PR security gates are enforced.

## Repository structure

```text
.
├── .github/
│   └── workflows/
│       └── devsecops-security.yml
├── security/
│   └── semgrep-rules/
│       └── custom-security.yml
├── reports/                  # Local generated reports; JSON files ignored by Git
├── .gitignore
└── README.md
```

The repository also contains the OWASP Juice Shop application source and its existing files.

## What I learned

- Integrating security tools into GitHub Actions
- Running SAST and secret scanning in a CI workflow
- Scanning dependencies, infrastructure configuration, and container images
- Reading JSON security reports and understanding severity levels
- Using GitHub Actions artifacts to retain scan results

---

**Disclaimer:** This is a learning and portfolio project built around OWASP Juice Shop. It is not a production-ready security gate or a certification of the application's security.
