# FURY MOBILE — Codemagic setup

1. Put this repository on GitHub/GitLab/Bitbucket.
2. In Codemagic choose **Add application** and connect the repository.
3. Keep `codemagic.yaml` in the repository root.
4. Create/connect an App Store Connect integration in Codemagic.
5. In `codemagic.yaml`, change `app_store_connect: codemagic` if your integration has another name.
6. The Apple Developer account must contain the App ID `com.fury.mobile`.
7. Add the missing `bass.framework` and `update-manager.framework` under `Frameworks/`.
8. Start the `FURY MOBILE iOS` workflow.
9. After a successful build, download the `.ipa` from Artifacts or enable TestFlight publishing.

Codemagic's current native iOS flow uses `xcode-project use-profiles` followed by
`xcode-project build-ipa`. App Store/TestFlight signing uses distribution type
`app_store` and the bundle identifier.
