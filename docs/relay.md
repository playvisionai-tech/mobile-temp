# Relay test environments (Android)

> **Where things live.** The file format and the Android build interface: [Relay v2 interfaces](https://github.com/playvisionai-tech/relay/blob/main/docs/relay-v2/interfaces.md). The procedure and
> who owns what: the company Skill [Onboard Repository on Relay](https://playvisionai.atlassian.net/wiki/pages/viewpage.action?pageId=251658244).
> This page: only what an app made from this template needs.

**Relay builds APKs for PRIVATE apps only.** Relay's validate and report workflows live in the
private `playvisionai-tech/relay` repository, and a public repository cannot call them.
This template is a public fork, so **this repository itself does not build on Relay**; it only
carries the files below for apps to copy.

Relay builds one APK per test environment, with that environment's backend URL baked in as
`EXPO_PUBLIC_API_URL` (`env.ts`).

## The files

- `.github/workflows/dispatch-android.yml`: the Relay entry point. Keep the workflow path and run
  name (Relay looks for this exact path and its `relay-build <buildRecordId>` run name), and set
  `validate.with.runner` to your runner's labels. It calls Relay's
  `android-validate.yml`, then your build, then Relay's `android-report.yml`.
- `.github/workflows/android-build.yml`: your build (sample here). It must meet the build contract.
- `.relay/environment.yaml`: artifact-only; replace `my-backend` with your backend's Relay name.

## Build contract

A `workflow_call` workflow that:
- takes inputs `sha`, `apiUrl`, `artifactName` (and optional boolean `e2eSignIn`);
- checks out `inputs.sha` and fails if `HEAD` differs;
- bakes `apiUrl` in as `EXPO_PUBLIC_API_URL`;
- uploads the APK as artifact `artifactName` (Relay passes `relay-apk-<buildRecordId>`);
- outputs `artifact-name`, `artifact-id`, `artifact-digest`, `file-name`, `file-sha256`,
  `source-sha`. A missing `file-sha256` makes the report a failure.

The build never gets `id-token`; only Relay's report job does.

## Onboarding a new app

1. Create the app with this repository's **Use this template** button and choose **Private**.
   Never fork this repository: a fork stays public and can never build on Relay.
   (Any private app in playvisionai-tech that meets the build contract works too.)
2. Relay owners add a registry row for the repo: its GitHub repo id, default branch and the
   `artifact:` repo.
3. Relay owners add the repo to Relay's GitHub tokens (dispatch, verification and reading
   `.relay/environment.yaml`: actions write + contents read; VM clone: contents read).
4. Your build and Relay's validate job run on YOUR runner: replace `runs-on` in `android-build.yml`
   with your own runner label, and set the same labels as `runner:` (a JSON array) in
   `dispatch-android.yml`. Only Relay's report jobs (`android-report.yml`) run on GitHub-hosted
   machines, so the repo also needs GitHub-hosted minutes.
5. The org Actions policy allows `playvisionai-tech/relay` workflows (org admin).
6. Optional Slack post: secret `SLACK_BOT_TOKEN` and variable `SLACK_BUILDS_CHANNEL` in the app repo.
7. Required: repository variable `EXPO_PUBLIC_CLERK_PUBLISHABLE_KEY`; the sample build stops without it.

No Terraform, Helm or Relay code change is needed per app.
