# Build Hamyar System 0.4.23 from private source

This branch builds the reviewed private source commit:

`ff459006fdab0994c435c1ac3c7aed0fdb8327a1`

The workflow `.github/workflows/build-hamyar-system-0.4.23.yml` checks out that exact commit from `Raminhashemi1/Hamyar-System`, runs SQLite/application smoke tests including direct posting on leaf general accounts at level 3, leaf subsidiary accounts at level 4 and detail accounts at level 5; verifies parent accounts with children are rejected; checks that standalone general/subsidiary postings remain visible in deeper report levels; reconciles trial balance, balance sheet, income statement and general ledger; publishes Windows x64, builds and silently installs/uninstalls the Inno Setup installer, verifies the installed application, creates the portable ZIP and SHA-256 checksums, publishes the prerelease `hamyar-system-v0.4.23-test`, downloads the published assets for hash comparison, and uploads a seven-day Actions artifact.

## User-visible changes

- Journal entry selection now offers the lowest active leaf account in levels 3, 4 or 5.
- Groups and subgroups remain non-postable; accounts with children cannot be selected for new postings.
- Account labels show the title first, then the full code and level; the account column, dropdown and search dialog are wider.
- Postings on detail accounts aggregate upward to subsidiary, general, subgroup and group reports.
- A standalone general or subsidiary account remains visible as a separate row in deeper report views, so no direct movement is lost.
- In-app training and the Persian user guide describe the new rule.

## Required repository secret

In this repository, configure `HAMYAR_REPO_READ_TOKEN` under Settings → Secrets and variables → Actions. It must be a fine-grained personal access token with read-only Contents access to the private `Raminhashemi1/Hamyar-System` repository.

## Download

After the workflow completes successfully, open the run in Actions and download the artifact named:

`HamyarSystem-Windows-x64-0.4.23-TestBuild`

The Release assets also include:

- `HamyarSystem-Setup-0.4.23-test-x64.exe`
- `HamyarSystem-Windows-x64-TestBuild-0.4.23.zip`
- `SHA256SUMS.txt`

The source repository remains private. This is a Windows x64 test build; back up existing data and validate migrated balances before using production records.
