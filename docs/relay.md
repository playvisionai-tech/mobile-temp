# Relay test environments (Android)

> **Where things live.** The file format and the Android build interface: [Relay v2 interfaces](https://github.com/playvisionai-tech/relay/blob/main/docs/relay-v2/interfaces.md). The procedure and
> who owns what: the company Skill [Onboard Repository on Relay](https://playvisionai.atlassian.net/wiki/pages/viewpage.action?pageId=251658244).
> This page: only what an app made from this template needs.

Relay can build one APK per test environment, with that environment's backend URL baked in as
`EXPO_PUBLIC_API_URL` (`env.ts`). An app made from this template isn't ready for it yet.

## Before the first Start

1. The Relay owners add the new app to the repositories whose Android build reports Relay
   trusts.
2. Add `.github/workflows/dispatch-android.yml`, the build job it calls (pvai-mobile's
   `dispatch-android.yml` and `android-build.yml` are the example) and an artifact-only
   `.relay/environment.yaml`, as the Skill's [Mobile apps: out of scope by design](https://playvisionai.atlassian.net/wiki/spaces/PH/pages/251658244/Onboard+Repository+on+Relay#Mobile-apps:-out-of-scope-by-design) lists. The
   workflow file is read from `master`, this template's default branch, and the build must check
   out the commit Relay passes as `inputs.sha`.
