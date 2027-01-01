# Build Hamyar System 0.4.22 from private source

This branch builds the reviewed private source commit:

`bdc162a968be0333d1179e765f25d9fcf6c3a4b9`

The workflow `.github/workflows/build-hamyar-system-0.4.22.yml` checks out that exact commit from `Raminhashemi1/Hamyar-System`, runs SQLite/application smoke tests including row-to-total and cross-level reconciliation for trial balance, balance sheet and income statement, applies accounting-correct trial-balance invariants (gross debit/credit movements and net balance), publishes Windows x64, builds and silently installs/uninstalls the Inno Setup installer, verifies the installed application, creates the portable ZIP and SHA-256 checksums, publishes the prerelease `hamyar-system-v0.4.22-test`, downloads the published assets for hash comparison, and uploads a seven-day Actions artifact.

## Required repository secret

In this repository, configure `HAMYAR_REPO_READ_TOKEN` under Settings → Secrets and variables → Actions. It must be a fine-grained personal access token with read-only Contents access to the private `Raminhashemi1/Hamyar-System` repository.

## Download

After the workflow completes successfully, open the run in Actions and download the artifact named:

`HamyarSystem-Windows-x64-0.4.22-TestBuild`

The Release assets also include:

- `HamyarSystem-Setup-0.4.22-test-x64.exe`
- `HamyarSystem-Windows-x64-TestBuild-0.4.22.zip`
- `SHA256SUMS.txt`

The source repository remains private. This is a Windows x64 test build; back up existing data and validate migrated balances before using production records.
