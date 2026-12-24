# Site IP Viewer

A browser extension that shows the IP address of the site in your current tab.

- **Toolbar badge:** `v4` or `v6` on every page. Green means it's the real IP your browser connected to; amber means it came from a DNS lookup. Hover the icon to see the full IP.
- **Popup:** the IP with a Copy button, every A/AAAA DNS record for the site (the one you're connected to is in bold), and a link to look the IP up on ipinfo.io.

## How to install

First, unzip the download and put the `site-ip-viewer` folder somewhere permanent. The browser runs the extension from that folder, so it stops working if you move or delete it.

**Chrome / Edge / Brave**
1. Open `chrome://extensions` (or `edge://extensions`, `brave://extensions`).
2. Turn on **Developer mode**.
3. Click **Load unpacked** and pick the `dist/chrome` folder inside `site-ip-viewer`.
4. Pin the extension from the puzzle-piece menu so the badge is visible.

**Firefox (142+)**
1. Open `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on…** and pick `dist/firefox/manifest.json`.
3. If no badge appears, open `about:addons` → Site IP Viewer → Permissions, and allow access to all websites.

Firefox removes temporary add-ons when it restarts, so repeat these steps after a restart. A permanent install needs the add-on signed through addons.mozilla.org.

## How to use

1. Visit any website, or reload a tab that was already open before you installed.
2. Look at the toolbar badge: `v4` or `v6` is the type of IP address. Green is the address your browser connected to, amber is from a DNS lookup.
3. Hover over the icon to see the full IP.
4. Click the icon for the popup. **Copy** copies the IP, **All DNS records** lists the site's other addresses, and **Look up IP info** opens ipinfo.io for that IP.

## Troubleshooting

- **Amber badge:** reload the page to capture the address your browser really connected to.
- **No badge:** browser pages such as `chrome://` and new tabs have no site IP. On a normal site, reload the page.
- **"Could not resolve":** the DNS lookup failed or was blocked by your network. Reload the page.
- **Chrome says the manifest is missing:** you picked the wrong folder. Pick `dist/chrome`, not `site-ip-viewer` or `src`.

## Rebuild after changing the code

Not needed to install. It needs only Python 3 (no packages):

```
python build.py --clean
```

This recreates `dist/chrome/`, `dist/firefox/` and a `.zip` of each. Then click the reload arrow on the extension's card in `chrome://extensions`, or **Reload** in Firefox's `about:debugging` page.

## How it works

1. When a page loads, the background script reads the server IP straight from the browser's network layer (`webRequest`, `details.ip`). This is the exact IP you're talking to, which matters for sites behind CDNs that return different IPs each lookup.
2. If the browser didn't make a network request (page from cache, back button, etc.), it falls back to a DNS-over-HTTPS lookup through Cloudflare, then Google. Only the hostname is sent. Opening the popup also does this lookup, to list all the DNS records.
3. If you browse through a proxy or VPN that does its own DNS, the "connected" IP will be the proxy's.

## Files

```
build.py              Python build script (manifests, icons, zips)
src/background.js     IP capture, DNS fallback, badge
src/popup/            Toolbar popup (HTML, CSS, JS)
dist/                 Built extensions, ready to load
```
