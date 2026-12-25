# What Clove connects to

Clove has no servers, no account and no telemetry. This page lists every connection
the browser makes by itself. If you find one that is missing here, that is a bug:
please open an issue.

The list was last compared with the code on 25 December 2026.

## By itself

| When | Connects to | Why | Turn it off |
| --- | --- | --- | --- |
| Shortly after the first start, then about once a day | The projects that write the block lists: `ublockorigin.pages.dev` and `malware-filter.gitlab.io` | New versions of the lists for ads, trackers, malware and phishing | Settings > Privacy and security > Protection and connections |
| You have installed extensions | `clients2.google.com` (Chrome Web Store, run by Google) | Checks for extension updates | Settings > Privacy and security > Protection and connections |
| Two minutes after the start, then about once a day, if updates are set up in your version | The address for updates that is built into Clove. With releases on GitHub: `github.com` and GitHub's download servers | New versions of Clove | Settings > Privacy and security > Protection and connections |

If one of the list servers does not answer, Clove tries a copy at `ublockorigin.github.io`,
`cdn.jsdelivr.net`, `curbengh.github.io` or `phishing-filter.pages.dev`. Nothing about you or
your copy of Clove is sent with these downloads. Most lists also come with Clove, so blocking
works from the first page. The list of phishing pages arrives with the first download.

Like any connection, these show your IP address to the server they reach.

## Updates of Clove

The About page says "Updates are not set up in this version" if your copy has no address for
updates. Such a copy never makes this connection.

Otherwise Clove downloads one small file that names the newest version. If there is a new one, it
also downloads that version. The requests contain no version, no identifier, no cookies and nothing
about your Mac, only the name "Clove". The server still sees your IP address, the time and which file was
downloaded. With releases on GitHub, that server is GitHub, and
[its privacy statement](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement)
applies. It also counts how often a file was downloaded.

With automatic updates off, Clove connects only when you choose "Check now" on the About page. An
update that was already downloaded is still installed when you quit.

## When you do something

| What you do | Connects to |
| --- | --- |
| Open a page | That site, and the other sites it loads content from, unless they are blocked |
| Search | The search engine you chose |
| Choose "Check now" on the About page | The address for updates, if there is one |
| Install an extension | The Chrome Web Store |
| Use a passkey from your phone | A relay between the Mac and the phone, run by Apple for iPhones and by Google for Android. What it passes on is encrypted |

Search suggestions are off, so what you type in the address bar is not sent
anywhere until you press Return.

## Passwords

Saved passwords stay on your Mac. They are encrypted, and the key for them is in the Keychain of
macOS, in the entry "Clove Storage Key". Clove does not send them anywhere, does not check them
online, and does not copy them to other devices. Make a backup yourself: Passwords > Settings >
Download file. That file is not encrypted, so delete it when you no longer need it.

## What is off, and why

| Feature | Why it is off |
| --- | --- |
| Crash reports | Clove has no server to receive them |
| Automatic updates, in versions without an address for updates | There is no place to get them from |
| Push notifications while a site is closed | They need a server that Clove does not run |
| Search shortcuts such as `!w` | The list needs a server that Clove does not run |
| Sign-in page detection on public Wi-Fi | It needs a server that Clove does not run |
| Protected video (Widevine) | Clove has no source for this closed component yet |

You can run a compatible server of your own and enter its address in
Settings > Privacy and security > Protection and connections.

## What stays on your computer

The home page can show pages you visited, bookmarks, downloads, your reading list, a
note, plans and things to do. All of it comes from your own copy of Clove and stays
there. It is not synced, and the home page asks no server for anything. The moving
backgrounds are drawn by your computer. Private windows have a page of their own that
shows none of this.

## Protection that is on by default

- Ads, trackers, malware and phishing sites are blocked by Clove itself, without an extension.
- Third-party cookies are blocked.
- Secure connections are used first, and Clove asks before it opens an insecure page.
- Sites are told not to sell or share your data, through Global Privacy Control.
- Fingerprinting is made harder by adding small changes to what sites can measure.

## Limits

- Clove does not include Google Safe Browsing. The malware and phishing lists cover
  part of that, but not all of it.
- Certificate revocation lists arrive only with a new version of Clove, so a stolen
  certificate can stay trusted for longer than in a browser that updates them daily.
- No browser can block every ad or tracker, or make you anonymous.
