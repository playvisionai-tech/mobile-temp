# Relay test environments (Android)

Relay can build one APK per test environment, with that environment's backend URL baked in as
`EXPO_PUBLIC_API_URL`. An app made from this template isn't ready for it yet: Relay trusts Android
build reports only from pvai-mobile, so the Relay owners must first add the new app. Relay runs the
workflow file from `master` (this template's default branch) and passes the requested commit as
`inputs.sha`; the build must check out that commit. After that, the company Skill "Onboard Repository on
Relay" adds the remaining pieces:

- `.relay/environment.yaml` (artifact only, depending on your backend's `PUBLIC_URL`);
- `.github/workflows/dispatch-android.yml` and the build job it calls (pvai-mobile's
  `dispatch-android.yml` and `android-build.yml` are the example), passing `apiUrl` as
  `EXPO_PUBLIC_API_URL` and uploading the artifact `relay-apk-<buildRecordId>`;
- the repository variables for the build report.

iOS has no Relay path.
