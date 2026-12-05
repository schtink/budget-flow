# Budget Flow 1.0 — initial Android source build

Private, offline cash-flow forecast. No network permission. Data is stored on-device; JSON backups are unencrypted, so keep them private.

## Build with GitHub
1. Extract this ZIP. Create a **private** GitHub repository, preferably using GitHub Desktop or git to preserve the hidden `.github` directory.
2. Commit and push the contents of the extracted project (including `.github/workflows/build.yml` and `budget.jks`) to the repository root.
3. Open Actions > Build Android APK > latest run. If needed, enable Actions and run the workflow manually.
4. Once successful, download the BudgetFlow-APK artifact, unzip it, and transfer the APK to your Pixel. Open it and allow installation from that source when prompted.
5. Keep the signing keystore private and backed up. Future versions must use the same key and application ID; increment versionCode for updates. The included key and password are for private personal use only, not public distribution.

## Use
Add accounts with a balance and the date from which to start forecasting. Enter income as positive and expenses as negative. Tap a transaction to edit or delete an occurrence or series. Use Recurring to edit the original schedule. Hide past months without discarding their effect on balances. Use the menu to export/restore JSON backups.

## Limitations
Source has not been compiled or tested on Android because the SDK/Gradle are unavailable in the authoring environment. Transfers generate paired entries but later edits are independent. No CSV import/export yet; manual entry and JSON backup are supported. Credit cards use negative balances for debt. Dates use YYYY-MM-DD. The UI uses native Android Java widgets and JSON persistence rather than Compose/Room. Same-day items follow insertion order. Test with dummy data before relying on forecasts. No bank connections.
