# HafizQuest Android

Native Android WebView wrapper for the existing HafizQuest web app at https://hafizquest.vercel.app/. Website source in the repository root remains unchanged.

## Build an installable APK with GitHub Actions

Open **Actions → Build HafizQuest Android APK → Run workflow**, or open a PR with these files. When the build succeeds, download the artifact named **HafizQuest-Android-APK**. Extract its ZIP and install `app-debug.apk` on an Android phone.

A debug APK is signed with GitHub Actions' ephemeral debug key. For future upgrades and distribution, make a release signing key and configure secure signing; do not publish the debug build as a production release. Android System WebView is still required, but Chrome browser launching is not. The app needs Internet to fetch the website.

## Local build

With JDK 17, Android SDK 35 and Gradle 8.9: `cd android && gradle assembleDebug`.
