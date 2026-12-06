# Google Play releases · 安卓发布

The production workflow checks out `main` from the private `zxdong262/sunwake-ridge` repository, restores its checksum-pinned inputs, and runs its Android build and signing script. The runner sends the signed AAB directly to Google Play. Anyone who installs the game can inspect the web assets bundled for offline play.

## Organization secrets

In the **zxd-games** organization, open **Settings → Secrets and variables → Actions**. For each secret choose **Selected repositories** and grant access to **fly-not-high**.

| Secret | Value |
| --- | --- |
| `SUNWAKE_SOURCE_TOKEN` | A fine-grained GitHub token owned by an account with access to `zxdong262/sunwake-ridge`, scoped to that repository with **Contents: Read-only**. It reads both source and release assets. |
| `ANDROID_RELEASE_KEYSTORE_BASE64` | Base64 of this game's Google Play **upload** keystore file. |
| `ANDROID_RELEASE_KEYSTORE_PASSWORD` | Keystore password. |
| `ANDROID_RELEASE_KEY_ALIAS` | Alias of the upload key in that keystore. |
| `ANDROID_RELEASE_KEY_PASSWORD` | Password for that alias. |
| `GOOGLE_PLAY_SERVICE_ACCOUNT_JSON` | Full service-account JSON key. Enable the Google Play Android Developer API and grant this account app access and permission to release to production in Play Console. |

## First upload

Create **Fly Not High** in Play Console for package `io.github.zxdong262.flynothigh`. Enroll in Play App Signing and use this game's upload key. From a clone of the private source, follow `scripts/android/README.md` to build a signed AAB with `scripts/android/build-play.sh 3` (or a higher unused code). Upload that bundle in the console and complete the required listing, policy and production-access steps for your account.

## Subsequent releases

On the **Actions** tab, select **Publish Fly Not High to Google Play → Run workflow** on `main`. Enter an unused version code greater than every previous upload. The workflow submits a completed release to the **production** track. Google Play review and your managed-publishing settings determine when it becomes available.

首次发布时，在 Play 管理中心创建应用、设置 Play 应用签名，手动上传使用正式上传密钥签名的 AAB，并完成上架资料及账号所需的正式版权限申请。后续在本仓库的 Actions 页面手动运行发布工作流，输入递增的版本号即可提交到正式版轨道。

[Google Play Developer API setup](https://developers.google.com/android-publisher/getting_started) · [Upload action and first-upload requirement](https://github.com/r0adkll/upload-google-play)
