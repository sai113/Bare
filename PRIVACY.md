# Bare privacy policy

**Effective:** 13 December 2026. This policy covers the Bare web browser for Windows, every version.

## In short

- **The Bare project collects no personal data.** Bare has no accounts, no servers of its own, no analytics, no telemetry and no crash reporting.
- **What you do in Bare stays on your computer**: history, cookies, bookmarks, saved passwords and settings are stored locally, and only you can delete them.
- **Bare talks to the internet only for the things you'd expect**: the websites you visit, the search engine and secure DNS provider you choose, and checks for Bare's own signed updates (from GitHub). Each is described below.

## Who is responsible

Bare is an open-source project published at [github.com/sai113/Bare](https://github.com/sai113/Bare) by its maintainer, GitHub user [sai113](https://github.com/sai113). You can reach the maintainer through [GitHub issues](https://github.com/sai113/Bare/issues), or privately through the repository's [security reporting](https://github.com/sai113/Bare/security).

## What Bare stores on your computer

Bare keeps your data in your Windows user profile, in `%LOCALAPPDATA%\Bare`, readable only by your Windows account (and administrators of the PC). None of it is sent to the Bare project or anyone else.

| Data | What it contains | Where | How long it's kept |
|---|---|---|---|
| Browsing history | Addresses and titles of pages you visit, when you last visited them, and how often | `history.txt` | Until you remove it |
| Cookies, site storage and cache | What websites store in your browser: cookies, local storage, IndexedDB, service workers, cached files, per-site zoom levels | `Default\` (the Chromium engine's profile) | Until the site removes it, it expires, or you clear it |
| Bookmarks | Names, addresses and folders | `bookmarks.json` | Until you delete them |
| Saved passwords | Site, username and password for logins you chose to save, plus sites where you chose "Never" | `passwords.dat`, **encrypted with Windows DPAPI** so only your Windows account can read it | Until you delete them |
| Settings | Your choices in Settings, including your search engine, sites where blocking is off, and secure DNS and proxy settings (such as a proxy address you enter) | `settings.txt` | Until you change them |
| Site permissions | Camera, microphone, location and similar answers you gave a site | `Default\` and `session-permissions.txt` | Until Bare closes: Bare resets them then |
| Downloads | The files you download | Your Downloads folder (or where you choose) | Until you delete them. The list on `bare://downloads` is kept only while Bare is open |
| Update information | When Bare last checked for updates, a log of installed updates (file names and copy results), and update packages waiting to be installed | `update\` | Replaced by later checks and updates |
| Filter-list cache | A compiled copy of the built-in ad-blocking lists (no personal data) | `adblock-*.dat` | Replaced when the lists change |
| Engine log | Technical error messages from the Chromium engine | `chrome_debug.log` | Overwritten over time |

**Private windows** use a temporary folder that's deleted when the window closes. Nothing from a private window is added to your history, saved passwords or cookies. Files you download stay in your Downloads folder.

**Importing.** Bare reads another browser's bookmarks (Chrome, Edge or Brave) only when you click **Import**, and reads a password export (a CSV file) only when you choose one. It then offers to delete that file, because it holds your passwords unencrypted.

## What Bare sends over the internet

### Websites you visit

Like any browser, Bare connects to the sites you open. They receive your IP address, the requests your browser makes, and cookies they've set, and they can run their own code. Each site's own privacy policy applies. Bare limits what sites can learn:

- it blocks known ads, trackers and malware sites;
- it blocks third-party cookies;
- it uses HTTPS only;
- it refuses notification requests;
- it forgets permissions when it closes.

### Search

When you type something in the address bar that isn't a web address and press Enter, Bare sends it to your chosen search engine. DuckDuckGo is the default; you can choose another in Settings. New tabs open that search engine's home page, unless you turn this off in Settings. Address-bar suggestions come only from your own history and bookmarks on your computer: nothing you type is sent anywhere before you press Enter.

### Secure DNS (optional)

If you choose a secure DNS provider in Settings → Network (Cloudflare, Google, Quad9, AdGuard, Mullvad, NextDNS, CleanBrowsing, OpenDNS, or a custom one), the names of the sites you visit are looked up through that provider, and its privacy policy applies. When you choose one, Bare first sends it one test lookup (for `example.com`). With **Automatic** (the default), lookups go through your computer's usual DNS provider, encrypted if it supports that.

### Bare's own updates

To keep Bare secure, it checks for updates **once a day** (if "Update automatically" is on) and whenever you click **Check now**:

- **New versions of Bare** are checked for and downloaded from GitHub (`github.com`). GitHub is operated by GitHub, Inc., a subsidiary of Microsoft, and sees your IP address and a standard browser request; its [privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement) applies.
- **New Chromium engines** are checked for on GitHub too. When you click **Update engine**, the engine is downloaded from the Chromium Embedded Framework's official build server (`cef-builds.spotifycdn.com`, hosted by Spotify), which sees your IP address and a standard request.

These requests contain no account, identifier, browsing data or information about you beyond what any download includes. Updates install only if they're signed with the project's key.

### Windows Hello

When you ask to see a saved password, Windows Hello confirms it's you. That check is done entirely by Windows: Bare only learns whether it succeeded.

### What Bare never sends

Bare sends no analytics, telemetry, usage statistics or crash reports, and never sends your history, bookmarks, passwords, settings or any identifier anywhere. The Chromium engine inside Bare runs with Google's background services turned off, including:

- background networking and component updates;
- domain reliability reporting and network suggestions;
- translation and optimisation hints;
- autofill server communication and media-router (Cast) discovery.

Bare has no Google account sign-in, no sync and no extension store.

## Sharing and selling

The Bare project has no servers and receives none of your data, so it can't share or sell it. The only parties Bare's own features contact are those listed above: the websites you visit, your search engine, your secure DNS provider if you chose one, GitHub and the CEF build server.

## Deleting your data

Everything stays until you delete it:

- **History:** `bare://history` (Ctrl+H) → **Remove** an entry, or **Clear history**.
- **Cookies and cache:**
  - Settings → Privacy → **Clear cookies and cache**;
  - for a single site, click 🔒 in the address bar → **Clear cookies and site data**;
  - or turn on **Erase all browsing data on next start**.
- **Bookmarks:** `bare://bookmarks` (Ctrl+Shift+O) → **Delete**, or **Delete folder**.
- **Saved passwords:** `bare://passwords` → **Delete**.
- **Everything:** uninstall Bare from Windows Settings → Apps, and answer **Yes** when it asks whether to delete your browsing data. You can also delete the `%LOCALAPPDATA%\Bare` folder yourself while Bare is closed.

## Security

Saved passwords are encrypted with Windows DPAPI, web pages run in Chromium's sandbox, and updates are verified with a digital signature before they're installed. See [SECURITY.md](SECURITY.md) for details and for how to report a problem privately.

## Children

Bare is a general-purpose browser and isn't directed at children. The Bare project collects no data from anyone, including children.

## Changes to this policy

Any change to this policy is made in this file, so its full history is public in the repository's [commit history](https://github.com/sai113/Bare/commits/main/PRIVACY.md). Significant changes are also noted in the [changelog](CHANGELOG.md) of the Bare version that introduces them.
