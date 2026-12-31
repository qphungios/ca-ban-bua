# Cá Bẩn Bựa — iOS WKWebView starter

- App display name: Cá Bẩn Bựa
- Bundle ID: com.qphungios.cabanbua
- Website: https://humpy2887.itch.io/slice-that-fish
- Fullscreen WKWebView (no Safari address bar)
- Author credit: make by @qphungios

## Build notes
This is the Swift source starter, not a signed IPA. To produce an installable IPA,
open/create an iOS App project in Xcode on a Mac, add `CaBanBuaApp.swift`,
set the Bundle Identifier to `com.qphungios.cabanbua`, add the supplied icon
to the App Icon asset catalog, then Archive and export/sign with an Apple
development/distribution signing identity.

The web game still loads from the internet; it is not bundled offline.
