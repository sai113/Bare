# What's new in Bare

Each section becomes the notes of that version's GitHub release (`cargo xtask release` copies it into `dist/release-notes.md`). Write for people using Bare: what they'll notice, not how it was built.

## 0.9.2

- **Fixed: pages froze when they opened a pop-up message** (an alert, an "Are you sure?" confirmation, a question asking you to type something, or "Leave this page?"). Bare showed nothing and the page stopped responding. These now appear in a bar under the toolbar saying which site is asking, with OK and Cancel. This also fixes Delete and Rename on Bare's own pages (bookmarks, history, passwords).
- **Edit bookmarks and folders** on `bare://bookmarks` (Ctrl+Shift+O): **Edit** changes a bookmark's name, address and folder (that's also how to move it), and each folder has **Rename** and **Delete folder**.
- **Chromium 156 is available as an engine update** (Settings → About → Chromium engine → Update engine), for copies still on Chromium 154.
- **Fixed: choosing Cloudflare (1.1.1.1) for secure DNS stopped every website from loading.** Bare had the wrong address for Cloudflare's service. If you chose Cloudflare, it works again after this update, with nothing to change.
- **Secure DNS is checked before switching.** When you pick a provider in Settings → Network, Bare first asks it for one address. If it doesn't answer (a provider your network blocks, or a mistyped custom address), Bare keeps your current setting and says why, instead of leaving you with no working sites.

## 0.9.1

- **Fixed:** allrecipes.com, people.com, investopedia.com and the same publisher's other sites showed only a "Please allow ads" page. They load normally again, with ads still blocked.

## 0.9.0

- **Security fixes:**
  - A website could open your local files, or a fake "sign in" page made from a `data:` address, in a new tab through a pop-up or a link that opens in a new tab. Pop-ups and new-tab links now only open websites.
  - Clicking a bookmarklet (a `javascript:` bookmark) while a Bare page such as Settings was open would have run it inside that page, where it could change Bare's settings. Bookmarklets now only run on websites.
  - Opening a download now uses Windows' standard way of opening files, so an unusual file name can't confuse it.
- **Site menu:** click **🔒** at the left of the address bar (**⚠** on sites without HTTPS) to see whether the connection is secure, **clear that site's cookies and site data** (it reloads signed out), or turn ad blocking off for it.
- **Tabs are easier to tell apart:** each tab now has its own shaded background with space between tabs, and the current tab is highlighted.

## 0.8.0

- **🏠 Home button** next to reload (or Alt+Home): goes to your search engine's home page.
- **Cookie-consent services are now always blocked** (Cookiebot, OneTrust, Osano, TrustArc, Didomi, Sourcepoint, Usercentrics), not only with Hide cookie banners on. Most sites simply skip the banner. If one shows nothing until you accept cookies, click the blocked count in the toolbar to turn blocking off for that site.
- **More blocking:** FreeWheel video ads, impact.com affiliate tracking, OneSignal push notifications, LaunchDarkly live updates, Mailchimp click tracking inside pages (links in newsletters still open), and JW Player's analytics (its videos still play).
- **Intercom chat bubbles are blocked**, so the "chat with us" button disappears on sites that use it. Turn blocking off for a site if you need its chat.

## 0.7.0

- **🔊 on tabs that play sound.** Click it to mute the tab (it turns into 🔇); click again to unmute. The tab stays muted until you unmute it.
- **Windows Hello before showing a password.** On `bare://passwords`, **Show** now asks for your face, fingerprint or PIN first, like Chrome. After that, passwords can be shown for a minute without asking again.
- **Import passwords** from Chrome, Edge, Brave, Firefox, Bitwarden and other password managers: export them as a CSV file there, then use **Import passwords (CSV)…** on `bare://passwords`. Logins you've already saved are kept. Bare then offers to delete the CSV file, which holds your passwords unencrypted.
- **More blocking:**
  - YouTube's ad tracking and telemetry (`s.youtube.com` and others). Videos keep playing, but YouTube no longer records your watch history.
  - Instagram's tracking when other sites load it (instagram.com itself keeps working).
  - Branch link tracking, VK's retargeting pixel, and two malware sites.
- **Hide cookie banners** (Settings → Ad and tracker blocking) now also blocks the consent services behind the banners: Cookiebot, TrustArc, Didomi, Sourcepoint and Usercentrics.
- **What's new** in Settings → About opens these notes for the version you're running.

## 0.6.0

- **Chromium engine updates.** Settings → About now shows the Chromium version Bare runs on. When a newer one has been approved, **Update engine** installs it without waiting for a new version of Bare, so security fixes reach you sooner.
- **Fixed:** Settings → About → **Make default** opened File Explorer instead of Windows' Default apps settings.

## 0.5.0

- **New tabs open your search engine's home page** (Google, DuckDuckGo, …) with the cursor in the address bar. Settings → Search can make them blank instead.
- **Reader view.** On articles, press **📖** in the address bar (or F9) for clean, readable text without ads or clutter, in light or dark to match Windows.
- **Password vault.** Bare offers to save passwords when you sign in, and **🔑** in the address bar fills them in. They're encrypted for your Windows account. Manage them at `bare://passwords`.
- **History** (Ctrl+H) with suggestions as you type in the address bar.
- **Bookmarks bar** (Ctrl+D to bookmark, Ctrl+Shift+B to show or hide), with import from Chrome, Edge and Brave.
- **Lots of tabs** now fit: they shrink, and the rest are listed under **▾**. Hover a tab to see how much memory it uses.
- **Zoom indicator** (shows when a page isn't at 100%; click to reset) and **picture-in-picture** for videos (Alt+P).

## 0.3.1

- **Installer** (`BareSetup.exe`): installs Bare for your account, adds Start menu shortcuts (including a private window), and registers Bare as a browser so you can make it your default.

## 0.3.0

- First public release: Chromium with built-in ad and tracker blocking, HTTPS-only browsing, a downloads page, settings, permission prompts, find in page, secure DNS and proxy settings, and signed automatic updates.
