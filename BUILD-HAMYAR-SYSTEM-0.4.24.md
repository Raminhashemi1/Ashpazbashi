# Build Hamyar System 0.4.24 from private source

This branch builds the reviewed private source commit:

`515b4ce5753214bd1469fa7be9a0e978dabdfe56`

The workflow `.github/workflows/build-hamyar-system-0.4.24.yml` checks out that exact commit from `Raminhashemi1/Hamyar-System`, runs SQLite/application smoke tests, publishes Windows x64, builds and silently installs/uninstalls the Inno Setup installer, verifies the installed application, creates the portable ZIP and SHA-256 checksums, publishes the prerelease `hamyar-system-v0.4.24-test`, downloads the published assets for hash comparison, and uploads a seven-day Actions artifact.

## User-visible changes

- Adds an administrator-only action in Journal Management: `پاک‌سازی اسناد آزمایشی`.
- Lists only manually entered journal entries (`SourceModule='دستی'`) for the selected open fiscal year.
- Allows selection of draft and posted manual journals; linked journals/reversals are marked ineligible and protected.
- Documents created by bank, trading, settlement or other modules are never included.
- Creates a full database backup before the deletion operation.
- Physically removes selected journal headers, detail rows and individual audit events associated with those journal IDs.
- Retains one generic audit event that records the cleanup operation without preserving individual journal numbers or IDs.
- Preserves the five-level chart of accounts, account entity links, bank/person/member data and all other master data.
- Retains all 0.4.23 improvements for leaf-level posting, account display and reporting aggregation.
- Updates the in-app training, Persian user guide and cleanup test plan.

## Required repository secret

In this repository, configure `HAMYAR_REPO_READ_TOKEN` under Settings → Secrets and variables → Actions. It must be a fine-grained personal access token with read-only Contents access to the private `Raminhashemi1/Hamyar-System` repository.

## Download

After the workflow completes successfully, open the run in Actions and download the artifact named:

`HamyarSystem-Windows-x64-0.4.24-TestBuild`

The Release assets also include:

- `HamyarSystem-Setup-0.4.24-test-x64.exe`
- `HamyarSystem-Windows-x64-TestBuild-0.4.24.zip`
- `SHA256SUMS.txt`

The source repository remains private. This is a Windows x64 test build; back up existing data and validate the selected documents and resulting balances before using the cleanup feature on any production data.
