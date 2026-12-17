# Relay test environments (Android)

> **Where things live.** The file format and the Android build interface: [Relay v2 interfaces](https://github.com/playvisionai-tech/relay/blob/main/docs/relay-v2/interfaces.md). The procedure and
> who owns what: the company Skill [Onboard Repository on Relay](https://playvisionai.atlassian.net/wiki/pages/viewpage.action?pageId=251658244).
> This page: only what an app made from this template needs.

**Today only pvai-mobile can get APKs from Relay.** A new mobile app, including one made from this
template, needs a small Relay change first: its own build-report identity, and Relay accepting it.
Ask the Relay owners for that before you start.

With that change and the files below in place, Relay can build one APK per test environment, with
that environment's backend URL baked in as `EXPO_PUBLIC_API_URL` (`env.ts`).

## Before the first Start

1. Ask the Relay owners for the Relay change above, and wait until it is live.
2. Add `.github/workflows/dispatch-android.yml`, the build job it calls (pvai-mobile's
   `dispatch-android.yml` and `android-build.yml` are the example) and an artifact-only
   `.relay/environment.yaml`. The "Mobile apps" section of the
   [Skill](https://playvisionai.atlassian.net/wiki/pages/viewpage.action?pageId=251658244) lists
   what the Relay file and the workflow need. The workflow file is read from `master`, this
   template's default branch, and the build must check out the commit Relay passes as `inputs.sha`.
