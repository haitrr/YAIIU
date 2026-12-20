# Background Upload Cellular Data

## Purpose
YAIIU background uploads must not use cellular data unless the user allows it, and must start on their own once the device is back on Wi-Fi.

## Design
The extension creates PhotoKit upload jobs on any network. The cellular preference is enforced by each job's destination request: `URLRequest.allowsCellularAccess` is set to `SharedSettings.allowCellularBackgroundUpload` for both new and retried jobs, so the system holds a job while the device is on cellular and starts it when Wi-Fi connects. The extension does not monitor the network: nothing invokes it on a network change, so a job deferred in the extension would wait for an unrelated Photos invocation.

`BackgroundUploadPolicy.canCreateNewJobs(allowCellular:interface:)` in `YAIIU/Shared/BackgroundUploadPolicy.swift` remains the gate for uploads the app starts itself in the foreground (`ForegroundAutoUploadPolicy`).

## Settings
`SharedSettings.allowCellularBackgroundUpload` uses the App Group key `immich_allow_cellular_background_upload`. Missing values default to `true` for backwards compatibility. `SettingsManager` mirrors the value in app defaults, exposes `updateAllowCellularBackgroundUpload(_:)`, and syncs it to the extension. Logout/reset restores the default.

## Localization
The Settings toggle uses `backgroundUpload.allowCellular`, translated in all supported locales: English, Traditional Chinese, Simplified Chinese, Japanese, Korean, Spanish, German, and French.

## Limits
Jobs waiting for Wi-Fi count against PhotoKit's in-flight job limit. A job stuck in flight for more than 24 hours is cancelled and recreated by the extension. Changing the preference applies to jobs created or retried afterwards; jobs already handed to the system keep the request they were created with.

## Testing
`YAIIUTests/BackgroundUploadPolicyTests.swift` covers the foreground gate: allowed Wi-Fi/cellular interfaces and rejected other, unavailable, and unknown states. The background behaviour needs a device: take a photo on cellular with cellular uploads off, join Wi-Fi with the app closed, and confirm the upload. Run the focused test with:

```sh
xcodebuild -project YAIIU/YAIIU.xcodeproj -scheme YAIIU \
  -destination 'platform=iOS Simulator,name=iPhone 17' \
  -only-testing:YAIIUTests/BackgroundUploadPolicyTests test
```
