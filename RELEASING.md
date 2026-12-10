# Google Play releases · 安卓发布

The production workflow checks out `main` from the private `zxdong262/sunwake-ridge` repository, restores its checksum-pinned inputs, and builds a signed AAB with Play Games Services enabled. Push the Play Games integration and its Gradle project and leaderboard IDs to the private repository's `main` before running the workflow. The runner sends the signed AAB directly to Google Play. Anyone who installs the game can inspect the web assets bundled for offline play.

## Repository secrets

In the **zxd-games/fly-not-high** repository, open **Settings → Secrets and variables → Actions** and add the following repository secrets.

| Secret | Value |
| --- | --- |
| `SUNWAKE_SOURCE_TOKEN` | A fine-grained GitHub token owned by an account with access to `zxdong262/sunwake-ridge`, scoped to that repository with **Contents: Read-only**. It reads both source and release assets. |
| `ANDROID_RELEASE_KEYSTORE_BASE64` | Base64 of this game's Google Play **upload** keystore file. |
| `ANDROID_RELEASE_KEYSTORE_PASSWORD` | Keystore password. |
| `ANDROID_RELEASE_KEY_ALIAS` | Alias of the upload key in that keystore. |
| `ANDROID_RELEASE_KEY_PASSWORD` | Password for that alias. |
| `GOOGLE_PLAY_SERVICE_ACCOUNT_JSON` | Full service-account JSON key. Enable the Google Play Android Developer API and grant this account app access and permission to release to production in Play Console. |

## First upload

Upload the first signed bundle for `org.electerm.flynothigh` in Play Console to register it with Google Play. Once Play accepts the app's bundle and production access is available, run the workflow with **first_release** checked to create a draft on the production track. Open that draft in Play Console to finish preparing the release and send it for review.

## Subsequent releases

On the **Actions** tab, select **Publish Fly Not High to Google Play → Run workflow** on `main`. Enter an unused version code greater than every previous upload. The workflow submits a completed release to the **production** track with the release note `check https://fly-not-high.electerm.org for detail`. Google Play review and your managed-publishing settings determine when it becomes available.

首次发布时，在 Play 管理中心创建应用、设置 Play 应用签名，手动上传使用正式上传密钥签名的 AAB，并完成上架资料及账号所需的正式版权限申请。后续在本仓库的 Actions 页面手动运行发布工作流，输入递增的版本号即可提交到正式版轨道。

[Google Play Developer API setup](https://developers.google.com/android-publisher/getting_started) · [Upload action and first-upload requirement](https://github.com/r0adkll/upload-google-play)

# iPhone and iPad releases · iOS 发布

Run **Actions → Fly Not High iOS** on `main`. The default run tests iPhone and iPad simulators against the private game repository's `main`. After testing the source you want to release, select **upload** to sign and upload it to App Store Connect. Select **test_before_upload** to run both simulator suites in the same job before signing. Review and release take place in App Store Connect.

See the [iOS release guide in the private source repository](https://github.com/zxdong262/sunwake-ridge/blob/main/scripts/ios/README.md) for local tests, Game Center, the App Store Connect record, signing credentials, and the submission checklist. The Apple upload key and Distribution signing identity are organization Actions secrets restricted to selected repositories. `IOS_PROFILE_BASE64` and the existing `SUNWAKE_SOURCE_TOKEN` are repository secrets.
