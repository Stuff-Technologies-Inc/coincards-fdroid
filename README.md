# Coincards for Android: public alpha (F-Droid repository)

Public alpha builds of the Coincards Android app: buy gift cards with Bitcoin and Lightning in
the five Coincards stores. This repository holds only the built app and its signed F-Droid
index; the app's source code is private. It is not the official F-Droid catalogue.

**Alpha:** expect rough edges. Report problems with a screenshot through
[coincards.com/ca/contact-us/](https://coincards.com/ca/contact-us/).

Current version: **0.2.0 alpha**.

## Option 1: install through F-Droid (gets updates)

1. Install [F-Droid](https://f-droid.org) (or a compatible app such as Droid-ify or Neo Store).
2. On the phone, open this link and choose to open it in F-Droid:
   [https://raw.githubusercontent.com/Stuff-Technologies-Inc/coincards-fdroid/main/repo?fingerprint=08681E3122C581E5BDF2518BBC554CEE8E6F63D2ACEAF18100689918021D5A67](https://raw.githubusercontent.com/Stuff-Technologies-Inc/coincards-fdroid/main/repo?fingerprint=08681E3122C581E5BDF2518BBC554CEE8E6F63D2ACEAF18100689918021D5A67)

   Or in F-Droid: Settings → Repositories → + , then paste
   `https://raw.githubusercontent.com/Stuff-Technologies-Inc/coincards-fdroid/main/repo`
   and the fingerprint below.
3. Search for **Coincards** and install. New alpha builds show up as updates.

Repository signing key fingerprint (SHA-256):
`08681E3122C581E5BDF2518BBC554CEE8E6F63D2ACEAF18100689918021D5A67`

## Option 2: download the APK

Download `coincards-android-0.2.0-alpha.apk` from the
[0.2.0 alpha release](https://github.com/Stuff-Technologies-Inc/coincards-fdroid/releases/tag/v0.2.0-alpha)
and open it on the phone (allow installs from your browser or file manager when asked).

APK SHA-256: `5b8ba2d9de2dc3d52f05d5993a1f16fa49ad810ca6c68335b048439c9a43eae2`

## App signing key

From 0.2.0 on, Coincards builds are signed with the Coincards app signing key (SHA-256):
`6B:96:6C:56:1D:8F:22:77:AC:A8:45:41:49:31:9C:E8:56:8C:2A:94:36:37:7B:0A:F7:12:54:F5:7A:A7:6E:E4`

If you installed the 0.1.0 test build, it was signed with a different (test) key, so Android
will not update it. Uninstall Coincards once, then install 0.2.0. Later alpha builds update
normally.
