# Build An IPA For ESign

This repository cannot produce an installable iPhone app directly on Windows because iOS apps must be compiled with Xcode on macOS.

The workflow in `.github/workflows/build-unsigned-ipa.yml` builds an unsigned `.ipa` on GitHub Actions. That output is the file you can download and import into ESign.

## How to get the IPA

1. Push this project to GitHub.
2. Open the `Actions` tab in the repository.
3. Run the `Build Unsigned IPA` workflow.
4. When it finishes, open the workflow run.
5. Download the artifact named `SUVATIMI-H-unsigned-ipa`.
6. Extract the downloaded artifact zip and take out `SUVATIMI-H-unsigned.ipa`.

## How to use it with ESign

1. Move `SUVATIMI-H-unsigned.ipa` to your iPhone.
2. Open ESign.
3. Import the IPA.
4. Sign it with the certificate/profile you use in ESign.
5. Install the signed app.

## Important note

The app currently includes capabilities such as push notifications and associated domains. Whether those features work after signing in ESign depends on the certificate and provisioning profile you use there. If ESign fails during signing, the next step is usually to remove unsupported capabilities from the app project.