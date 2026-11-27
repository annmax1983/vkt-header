# vkt-header

English | [中文](languages/README_zh.md) | [Español](languages/README_es.md) | [Deutsch](languages/README_de.md) | [日本語](languages/README_ja.md) | [Français](languages/README_fr.md)

Global HTTP request header modifier for Chrome, Edge and Firefox. Rules are matched by **domain only** (case-insensitive, path ignored) and apply to **every tab** — there is no tab isolation and no per-tab state.

> Chrome · Edge · Firefox · Manifest V3 · Session Rules · Domain Matching · Global

---

## Why vkt-header?

Most header modifiers change headers globally, or require fiddly per-tab state. vkt-header keeps it simple: a rule is matched by the **domain** of the requested URL and applies everywhere, in every tab, the moment it is enabled.

| Advantage | Detail |
|-----------|--------|
| 🌐 **Domain Matching** | Rules match the domain only, case-insensitively. Paths are ignored. |
| 🔗 **Any Tab** | A rule applies in every tab — nothing is bound to a specific tab. |
| 🌍 **Global Rules** | Leave the Match URL empty and the rule applies to **all requests**. |
| 🧹 **Auto Re-apply** | Session rules vanish on browser restart; vkt-header re-applies all enabled rules automatically when the browser starts. |
| ⚡ **Inline Editing** | Add/edit headers directly in the panel — Chromium side panel or Firefox sidebar. No separate editor. |
| 🎯 **Presets** | One-click presets: iPhone, Android, iPad, Googlebot, Referer, X-Forwarded-For. |

---

## Core Feature: Domain Matching

Each rule has a **Match URL** field, but only the **domain** part is used:

- Matching is **case-insensitive** (`EXAMPLE.COM` = `example.com`)
- Paths are ignored (`https://example.com/api` behaves exactly like `example.com`)
- A leading `www.` is optional — `https://www.cnblogs.com/` and `https://cnblogs.com/` match the same rule
- Other subdomains (`pic.cnblogs.com`, `blog.cnblogs.com`, …) do **not** match
- Optional **Include subdomains** toggle: when enabled, `example.com` also matches every subdomain (`pic.example.com`, `api.example.com`, …)
- The rule applies in **every tab**, to any request whose domain matches
- **Empty Match URL** = the rule applies to **all requests**

| What you type | Effective domain | Applies to |
|---|---|---|
| `example.com` | example.com | example.com and www.example.com, any path |
| `HTTPS://EXAMPLE.COM/api` | example.com | same — path is ignored |
| `https://www.cnblogs.com/` | cnblogs.com | cnblogs.com and www.cnblogs.com |
| `pic.cnblogs.com` | pic.cnblogs.com | pic.cnblogs.com and www.pic.cnblogs.com only |
| *(empty)* | — | **all requests** |

Enable a rule with its switch in the panel. The master switch at the top stops or resumes all rules at once.

---

## Features

| Feature | Description |
|---------|-------------|
| **Set / Append / Remove headers** | Overwrite, append to (Cookie, X-Forwarded-For…), or delete any header |
| **Request & response headers** | Modify request headers and response headers independently per rule |
| **Inline editor** | Edit headers directly in the panel — no popup/panel switching |
| **Rule system** | Save multiple header configurations as rules |
| **Domain binding** | Bind rules to a domain (case-insensitive, path ignored) |
| **Include subdomains** | Optional toggle: match every subdomain (`*.example.com`) |
| **Method filter** | Restrict a rule to one HTTP method (GET, POST, …) or leave it open |
| **Global rules** | Empty Match URL → applies to all requests |
| **URL tags** | Click the current page's domain to auto-fill the Match URL |
| **Per-rule switches** | Enable/disable each rule independently; master switch stops everything |
| **Presets** | Quick-add common headers: Mobile UA, Bot UA, Referer, XFF |
| **Any tab** | Rules are global — no tab isolation, no per-tab toggling |
| **Session rules** | `declarativeNetRequest` session rules — auto-clear on restart, auto-re-apply on browser start |
| **Request tester** | Enter any URL and see which rules match it, which headers each rule would set, and which rule wins when priorities collide — before you browse |
| **Toolbar badge** | The toolbar icon shows how many rules are currently active, at a glance |
| **Migrate from ModHeader / Header Editor** | Import their exported JSON files — see [Migration import](#migrating-from-modheader--header-editor) |
| **Export / Import** | Backup of all rules as plain JSON or as a passphrase-encrypted file (free to export; restoring a whole backup is Pro-only; a gzipped backup is accepted on import) |

Enable a rule with its switch in the panel. The master switch at the top stops or resumes all rules at once. To check what a rule will actually do, open the **request tester** (🔍 in the panel header): it runs a URL through the same matching logic the extension uses, and shows every header the final request/response would carry.

---

## Migrating from ModHeader / Header Editor

vkt-header reads the export/backup JSON files of both ModHeader and Header Editor (open **Settings → Import** in vkt-header and pick the file):

- **Carries over**: domains (including subdomain toggles), request and response headers, set/append/remove operations, method filters
- **Reported, never silently dropped**: rules bound to a tab, window or time window, redirects, response-body rewrites and custom functions have no equivalent here — the import tells you exactly what was skipped
- **Safe by default**: imported rules start **disabled**, and headers are never widened to "all sites" when the original scope can't be mapped — review the imported rules and switch on the ones you want
- **Toolbar badge**: after enabling, the toolbar icon shows how many rules are live

---

## Use Cases

| Scenario | How |
|----------|-----|
| **Mobile testing** | Apply iPhone/Android/iPad UA preset to simulate mobile devices |
| **API debugging** | Set Authorization, X-Custom-Header for REST/GraphQL requests |
| **Referer testing** | Modify Referer header to test hotlink protection |
| **Geo testing** | Set X-Forwarded-For to simulate different client IPs |
| **CORS testing** | Modify Origin header to test cross-origin policies |
| **Bot simulation** | Apply Googlebot UA to see how sites respond to crawlers |

---

## Free vs Pro

| | Free | Pro |
|---|---|---|
| Rules | 10 max | Unlimited |
| Headers per rule | 10 max | Unlimited |
| Domain / path / port / request-type matching | ✅ | ✅ |
| Global rules (empty URL) | ✅ | ✅ |
| Groups with a one-switch group toggle | ✅ | ✅ |
| Create a rule from a pasted cURL command | ✅ | ✅ |
| Request tester · toolbar badge | ✅ | ✅ |
| Migrate from ModHeader / Header Editor | ✅ (free quota) | ✅ |
| Export all rules as JSON | ✅ | ✅ |
| Import a JSON backup (replaces the whole set) | ❌ Pro only | ✅ |
| Sync between browsers | ❌ Pro only | ✅ |
| Presets | ✅ | ✅ |

Sync uses the account the browser is already signed into — Chrome sync, or the Microsoft account in Edge — through `chrome.storage.sync`. There is no VKT Header account and no VKT Header server in that path: the browser moves the data, we never see it. The payload is gzipped before it is stored, so the browser's roughly 100 KB account quota holds several hundred rules (100 rules that each carry a distinct token measure 81 KB as JSON and 17 KB compressed); sets beyond that are better moved with the JSON export. Sync is off by default.

**Encrypted backups.** The export panel offers two shapes. *Download JSON* is plain text: readable in any editor, diffable between versions, header values kept as-is. *Download encrypted* asks for a passphrase (8 characters minimum) and writes an AES-256-GCM envelope sealed with a PBKDF2-SHA256 key (310 000 iterations; salt and IV travel inside the file, so the format can be upgraded without breaking old backups). The passphrase never leaves the browser and is never stored anywhere.

⚠️ **There is no recovery.** A forgotten passphrase means that file can never be opened again — not by us, not by anyone. Nothing is escrowed, nothing can be reset. Keep the passphrase somewhere you will still have it in six months, or export plain JSON to a drive you control.

---

## Preview

<p align="center">
  <img src="screenshots/promo.png" alt="vkt-header Preview" width="640">
</p>

---

## Supported Browsers

| Browser | Status | Minimum Version | UI |
|---------|--------|------------------|----|
| Google Chrome | ✅ Fully supported | Chrome 114+ | Side panel |
| Microsoft Edge | ✅ Fully supported | Edge 114+ | Side panel |
| Mozilla Firefox | ✅ Fully supported | Firefox 140+ (desktop) | Sidebar |
| Other Chromium-based browsers | ⚠️ Basic compatible | Must support the SidePanel API | Side panel |

> **Firefox note:** the panel opens in Firefox's **Sidebar** (*View → Sidebar → vkt-header*) because Firefox has no SidePanel API — the `sidePanel` permission is not declared in the Firefox build. Header modification itself uses `declarativeNetRequestWithHostAccess` with session rules, exactly as on Chrome and Edge, so set / append / remove on request and response headers, domain matching, subdomain toggles, method filters, the request tester and the toolbar badge all behave the same. Firefox also asks for `storage`, `activeTab`, `tabs`, `<all_urls>` and the licence host.

---

## Installation

| Store | Link |
|---|---|
| Chrome Web Store | — not published yet (use Edge or Firefox) |
| Microsoft Edge Add-ons | [Install for Edge](https://microsoftedge.microsoft.com/addons/detail/oankkbickmjahhclbaldoejlokakoghn) |
| Firefox Add-ons (AMO) | [Install for Firefox](https://addons.mozilla.org/firefox/addon/vkt-header-modifier/) |

> Install only from the official stores above — avoid third-party download sites.

---

## Privacy

vkt-header follows privacy-by-design principles:

- ✅ All rules stored in the extension's local storage (`storage.local`) — **your rules are never uploaded — the only request is optional license validation**
- ✅ Session rules auto-clear on browser restart and re-apply automatically on browser start
- ✅ No analytics, no tracking, no cookies
- ✅ A header the browser refuses is reported on the rule card with a ⚠ — never a rule that silently does nothing
- ✅ For development and debugging purposes only

### Permissions

| Permission | Reason | Platforms |
|------------|--------|-----------|
| `storage` | Save header rules and settings locally | All |
| `activeTab` | Access the current tab (e.g. to read its URL in the panel) | All |
| `declarativeNetRequestWithHostAccess` | Modify HTTP request headers | All |
| `tabs` | Read the active tab's URL for the domain tag feature | All |
| `sidePanel` | Display the extension UI in a side panel | Chrome / Edge only — Firefox uses `sidebar_action` and needs no permission for it |

Firefox therefore shows one permission less than Chrome / Edge in *Add-ons Manager → Permissions*.

- [Full Privacy Policy](https://annmax1983.github.io/vkt-header/privacy-policy.html)

---

## FAQ

1. **Headers don't take effect after enabling a rule?**
   Try refreshing the page. DNR session rules apply to new requests, not already-loaded resources.

2. **Rules disappear after restarting the browser?**
   Session rules are cleared on restart by design, and vkt-header automatically re-applies all enabled rules when the browser starts.

3. **A header didn't change?**
   Chrome and Edge let `declarativeNetRequest` set `Host` and `Origin`, so almost every header works. Firefox needs host permission for the new `Host` value, which this extension already asks for. If the browser still refuses one of your headers, the rule card marks it with a ⚠ and names it — the rule is saved, that header simply does not apply.

4. **How do I transfer rules to another device?**
   With Pro, turn on **Settings → Sync**: rules then travel through the account your browser is already signed into (Chrome sync / the Microsoft account in Edge, via `chrome.storage.sync`) and never through our servers. Without Pro, or for a set too large for the browser's sync quota, use Export to download a JSON backup and Import it on the other device (Pro).

5. **The homepage / first navigation doesn't show the header?**
   DNR rules don't apply to requests served from the browser cache. After enabling a rule, hard-refresh the page (Ctrl+Shift+R) or reopen it — the navigation request will then carry the header. Cached sub-resources behave the same way.

6. **Headers missing right after the browser starts?**
   The background context wakes lazily (service worker on Chrome / Edge, event page on Firefox): the very first requests can fire before vkt-header has re-applied its session rules. Retry or refresh — every subsequent navigation carries the headers. This only affects the first moments after browser startup, not normal browsing.

---

## Copyright Disclaimer

1. This extension modifies HTTP request headers for development and debugging purposes only. All content and services of accessed websites belong to their respective owners.
2. Users shall not use this extension to bypass website security restrictions, access unauthorized content, or engage in any illegal activities.
3. Users shall comply with local laws and platform service terms when using this extension.

---

## Source Code Notice

> ⚠️ **This repository is for project showcase only — the full source code is not published here.** It contains the user documentation, release notes and support information for the extension.

> 📥 **Download and install only from the official browser stores:** Chrome Web Store · Microsoft Edge Add-ons · Firefox Add-ons (AMO). No offline installation package is distributed from this repository.

---

## License

Copyright © 2026 vkt-header. All rights reserved.

This software is closed-source proprietary software. Without official written authorization, the following are strictly prohibited:
- Decompiling, cracking, or modifying the program code
- Repackaging, redistribution, sharing, or commercial resale
- Embedding the program into other software for bundled distribution

---

## ❤️ Support

If you find vkt-header helpful, consider buying the developer a coffee!

**[👉 Click here to support](https://ko-fi.com/annmax?buyACoffee=true&ref=vkt-header)**

---

## Links

- **Official website:** https://annmax1983.com/
- **This extension:** https://annmax1983.com/extensions/vkt-header
- **Privacy policy:** https://annmax1983.com/privacy
- **Contact:** support@annmax1983.com
- **☕ Support this project (Ko-fi):** https://ko-fi.com/annmax?ref=vkt-header
