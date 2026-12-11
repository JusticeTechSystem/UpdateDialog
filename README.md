# JusticeTech Update Dialog

An in-app update dialog for modded/patched Android apps. It reads a small JSON file from GitHub, shows a themed dialog, downloads the APK inside the app with progress, and installs it.

Package: `com.justicetech.update`  ·  Dex: `classes16.dex`

## What's in this folder

| File | Purpose |
|---|---|
| `classes16.dex` | The dialog code. Add it to the app as an extra dex. |
| `invok.txt` | The smali line(s) that start the dialog. |
| `json.xml` | Template for the JSON file you host on GitHub. |
| `assets/ic_update.png`, `res/drawable/ic_update.png` | Optional icon files. |

## Setup

1. **Add the dex.** Copy `classes16.dex` into the app root. Use the next free name (`classesN.dex`) if `classes16.dex` already exists.
2. **Add the permissions** to `AndroidManifest.xml`:
   ```xml
   <uses-permission android:name="android.permission.INTERNET"/>
   <uses-permission android:name="android.permission.REQUEST_INSTALL_PACKAGES"/>
   <uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>
   <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
   ```
   `POST_NOTIFICATIONS` and `ACCESS_NETWORK_STATE` are optional. The first enables the download progress notification on Android 13+. The second is needed for the `wifiOnly` warning.
3. **Add the hook.** Open your main activity's smali and put the line from `invok.txt` inside `onCreate`, after `super.onCreate(...)`. `p0` must be the Activity/Context. If the method has too few registers, use Option B with a free register or raise `.locals`.
4. **Create the GitHub repo** (must be **public**) and upload your JSON, based on `json.xml`.
5. **Pick where the dialog reads the JSON** (see "Choosing the repo" below).
6. **Rebuild, sign and install.** Every future release must keep the **same package name and signing key**, or Android refuses the update.

## How the update check works

- The dialog appears when the JSON `versionName` is **different** from the installed app's `versionName`. The versionCode is ignored, so use any value you like (for example `999999999`).
- Just change `versionName` in the JSON (for example `2.26.40.83` to `2.26.40.84`) and every older install is prompted. Any difference counts, up or down.
- The JSON is fetched with a cache-buster and no-cache headers, so a change on GitHub reaches the app on its next launch.
- After the app is updated and its versionName matches the JSON, the dialog stops showing and the saved APK is deleted.

## Download and install behaviour

- **Resume.** If the connection drops, the dialog retries the same link up to 3 times and continues from the byte where it stopped. If the app is closed mid-download, the next Update tap resumes the partial file. A partial file is only reused for the same link and the same release; otherwise it is discarded.
- **Background download.** While downloading, the second button says **Hide**. It closes the dialog but the download keeps going, with a progress notification. When the file is ready, Android's install screen opens. Opening the app again shows the dialog back in its downloading state.
- **Staged rollout.** `rolloutPercent` (1 to 100) limits who sees an update. Each device gets a random number from 0 to 99 once and keeps it. It is offered the update when that number is below the percentage. Raise the value later to widen the rollout. A forced update ignores it.
- **Snooze.** The second button says **Remind me tomorrow**. Tapping it hides the dialog for that version for `snoozeHours` (default 24; 0 turns snoozing off and the button says "Later"). A new version is offered right away. A forced update cannot be snoozed.
- **Wi-Fi warning.** With `wifiOnly` set to `"1"`, a first tap on mobile data shows a warning with the size. Tapping again ("Download anyway") downloads. Saved downloads install without any warning.
- **Mirrors.** `downloadLinks` lists backup links. If a link fails or returns a web page, the next one is tried automatically.
- **Integrity.** If the JSON has `sha256`, the downloaded file must match it before it is installed. A mismatch deletes the file and asks you to download again.
- The APK downloads inside the app with a progress bar. Redirects are followed.
- The finished APK is **saved**. The dialog keeps showing **Install** for that version, even after the app restarts, until the app really is updated.
- Android 8+ needs "Install unknown apps" allowed for the app. If it is off, the dialog opens that settings page. Switching it on makes Android close the app. Reopen it and tap Install. The saved file installs right away, without downloading again.
- After you tap Install, the dialog switches to a live "Installing..." state (animated bar, buttons locked) while Android's confirm/installer screen runs.
- Android always force-stops an app while it replaces itself, and no app can prevent that. So the dialog cannot be on screen when the install finishes. Instead, the **first time the updated app is opened**, it shows an "Update installed" card with **Open** (continue into the app) and **Close** (exit the app).
- If you cancel or Android refuses the install, the dialog returns to **Install** and shows the reason.
- Before installing, the dialog checks the APK is valid, that its package name matches, and that its versionCode is not lower than the installed one. If a check fails, or Android refuses the install, the reason is shown in the dialog and kept until the next attempt.

## Choosing the repo

The JSON location is never fixed to one repo. It is resolved in this order, and the first one found wins:

1. **Runtime override.** Call `CustomUpdateDialog->setSource(Context, String)` with a link. It is saved on the device. Pass `null` or `""` to go back to the lower options.
2. **Link in the hook.** Option B in `invok.txt`.
3. **Manifest meta-data**, inside `<application>`:
   ```xml
   <meta-data android:name="jt_update_url" android:value="https://raw.githubusercontent.com/USER/REPO/refs/heads/main/app.json"/>
   ```
4. **Built-in default.** The `GITHUB_JSON_URL` constant in the dex.

Accepted link forms:

- Raw link: `https://raw.githubusercontent.com/USER/REPO/refs/heads/main/app.json`
- GitHub page link: `https://github.com/USER/REPO/blob/main/app.json` (converted to raw automatically)
- Shorthand: `USER/REPO/app.json` (uses branch `main`)

To let users pick a repo, call `setSource` from your settings screen, then call `checkAndShowUpdateDialog` again.

## JSON reference

| Key | Meaning |
|---|---|
| `versionName` | **Required.** Compared with the installed versionName. Any difference shows the dialog. |
| `downloadLink` | **Required.** Direct `.apk` URL. If it returns a web page, the dialog opens it in the browser. |
| `downloadLinks` | Optional array of mirror links, tried in order after `downloadLink`. |
| `rolloutPercent` | Optional, 1 to 100. Share of devices that are offered the update. Default 100. |
| `snoozeHours` | Optional. Hours that "Remind me tomorrow" hides the dialog. Default 24, 0 = off. |
| `wifiOnly` | `"1"` warns before downloading on mobile data. |
| `sha256` | Optional SHA-256 of the APK (hex). The file is rejected if it does not match. |
| `bannerImage` | Optional image URL shown at the top of the dialog, loaded in the background. |
| `new`, `improved`, `fixed` | Optional arrays of strings. Shown as sections headed "New", "Improved" and "Fixed". They replace `changelog` and `Msg` when present. |
| `versionCode` | Shown only. Never used to decide. |
| `Title`, `Msg`, `updateSize`, `releaseDate` | Texts shown in the dialog. |
| `changelog` | Array of strings. Replaces `Msg`. A line ending in `:` becomes a heading. |
| `theme` | `auto` (follows phone light/dark) · `dark` · `light` |
| `accentColor`, `accentColor2` | `#RRGGBB` colours for the button and ring. |
| `buttonText` | Label of the main button. |
| `forceUpdate` | `"1"` removes Later and makes the dialog undismissable. |
| `maxShows` | Max times to show per version. `0` means unlimited. Ignored when forced. |
| `browserOnly` | `"1"` opens `downloadLink` in the browser instead. |

## Release checklist

1. Build the new APK with the **same package name and signing key**.
2. Upload the APK somewhere with a **direct** link (for example a GitHub Release asset).
3. Edit the JSON: set the new `versionName` and the `downloadLink`.
4. Commit. Users see the dialog on their next launch.

## Troubleshooting

- **"JSONException: Unterminated object":** a comma is missing in your JSON, usually after the last line you edited (every line except the final one needs a trailing comma). The dialog repairs the common case of a missing comma at the end of a line, but check the file with a JSON validator.
- **Find out why nothing shows:** add `"debug": "1"` to the JSON. On launch the app then shows a toast such as `Update check: installed 2.26.39.80, GitHub 2.26.40.82 -> update available`. No toast at all means the JSON was not fetched (wrong link, private repo, no internet) or the dialog code hit an error (errors always show as a toast starting with `Update dialog error`). Remove the key when you are done.

- **Dialog never shows:** the repo is private, the link is wrong, the phone has no internet, or `versionName` equals the installed one.
- **"not a valid APK":** `downloadLink` points to a web page, not the file.
- **"Wrong app":** the APK's package name differs from the installed app.
- **Android refuses the install:** the signing key differs. The reason Android gives appears in the dialog.
- **Logo:** always the app's own launcher icon.
