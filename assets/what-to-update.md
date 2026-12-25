# Website maintenance notes

## APK releases

The download card reads the latest XoDos-Ark release from GitHub when the user slides to download. Do not hard-code a version number, release tag, or APK URL in the website code.

Publish an arm64-v8a Full APK whose filename includes `full` as a separate token (for example, `xodosark-0.8.0-full-arm64-v8a.apk`). Publish the Lite APK in the same release; including `lite` as a separate filename token is preferred. If the Lite filename has no `lite` token, the website treats the only non-Full arm64-v8a APK in that release as Lite.

The download card prefers arm64-v8a assets. If it cannot unambiguously find the selected build, it links to the latest GitHub Releases page rather than sending the user to the wrong APK. That fallback already uses `/releases/latest/`, so no website change is needed for each new release.

## Contributors

The live GitHub contributor roster is loaded by `main.js`.
