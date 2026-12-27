# Sync

Sync keeps bookmarks, rooms, the home page and some settings the same on your computers. Clove has no server for this.
The data goes through your own Google Drive, and it is locked before it leaves your computer.

## What is synced

| | |
| --- | --- |
| Bookmarks | All of them, with folders and their order |
| Rooms | Name, sign, color and order. Tabs stay on their computer |
| Home page | Look, note, plans and things to do. A photo stays on its computer |
| Settings | Layout, look, toolbar, tabs, sizes of letters, languages, and which built-in search engine you use |
| Passwords | If you leave "Sync my passwords too" ticked: saved sign-ins with their notes, and sites that never ask |

Never synced: passkeys, tabs, history, downloads, extensions, permissions of websites, folders on your disk, start pages, proxies,
certificates, and the switches for protection. Somebody who gets at one of your computers must not make the others less safe.

## How it is locked

- Your sync password makes a key with scrypt (N 131072, r 8, p 1, a random salt). That takes a moment and 128 MB of memory
  on purpose, so guessing many passwords is expensive.
- This key opens a second, random key. It locks every file with AES-256-GCM. Each file also belongs to its name, its
  account and a number that only grows, so files cannot be swapped, changed or replaced by old ones without Clove noticing.
- The password is never saved. The random key is saved on your computer, encrypted with Clove's key. On a Mac this key is in the Keychain, on Windows the
  system protects it for your own Windows account.
- The recovery key is the random key itself, as text. It also works after you changed the password.

In Drive there is one file with the locked key and one file for each computer. A computer only writes its own file.

### Passwords

Passwords have their own switch. When you turn sync on, they are included if you leave the tick there, and your computer asks once if it is you. They need a sync password that is hard to guess. They are in files of
their own, with a key of their own. A computer without the switch never downloads these files.

- A password counts as deleted only if Clove itself saw you delete it. If it is just missing, for example because the system did not open it, it comes back.
- If many are missing at once, Clove changes nothing and says so.
- If two computers have another password for the same account, the one changed later wins. The other one is kept as the previous password of
  that account on the computer that had it.
- Copies from before a change are encrypted with Clove's key, never readable text.
- Turning the switch off keeps the passwords on this computer and removes its file from Drive.

## How changes are joined

Every computer remembers for each thing when it was changed last, and reads the files of the others. The newer change wins,
for each field: one computer can rename a bookmark while another one changes its address.

- Something that was deleted comes back if somebody changed it after that.
- A bookmark in a folder that is gone goes to "Other bookmarks".
- If two computers changed the note without knowing of each other, both texts are kept, one below the other.
- The first time, a bookmark with the same name and address in the same folder counts as the same. Everything else is kept from both.
- The time comes from Google's answers, so a computer with a wrong clock does not win.

## What protects you from losing something

- Before the first time, and before a change by another computer that removes or replaces something, Clove saves a copy in "Sync Backups" in your
  own folder (the newest ten). "Undo" in the settings takes the last such change back. What was added stays.
- If more than 10 bookmarks and more than a fifth of all would be deleted, or all, Clove asks first.
- An empty, damaged, cut or old answer from Google is a fault: Clove changes nothing and tries again later.

## When Clove asks Google

- 3 seconds after your last change, and at most every 10 seconds.
- While you use Clove, every 20 seconds one small request asks whether another computer wrote something. Otherwise every 2 minutes. Files are only
  downloaded if they are new.
- When you come back to Clove, when the computer wakes up or is unlocked, and when the network returns.
- Not at all while the screen is locked or the computer sleeps. If Google does not answer, Clove waits longer each time, up to an hour.

## Limits

- Changes arrive after some seconds, not at once: usually in less than half a minute while you use both computers, and in some
  minutes on one that is on but not used. Nothing is synced while the screen is locked or the computer sleeps.
- At most 60,000 things or 8 MB.
- Old deletions are forgotten after half a year. If a computer was away for longer, and was also taken off the list, its bookmarks from that
  time can come back.
- Clove judges the strength of the sync password where it is typed. If a computer without synced passwords changes it to a weaker one, the
  others keep syncing passwords under it until you enter it there.
- Changing the password does not make a new key. If somebody knew the old password and has a copy of the old files, start over instead.
- Locking hides what is in the files, not that they exist. See [PRIVACY.md](PRIVACY.md).
- Without the password and the recovery key nobody can open the copy. The data on your computers is not affected: you can start over from one of them.

## For builders

Sync needs an OAuth client of Google, type "desktop app", with the scope `drive.appdata`. Save its JSON file outside the repository:

    CLOVE_GOOGLE_CLIENT=~/google-client.json tools/clove build

Without it, the app is built without sync and does not show it. The secret of a desktop client is in every copy of the app and
does not protect anything by itself. It still does not belong into the repository or into logs.

A copy with the entry `CloveSyncTest` in its Info.plist talks to a pretend Google on the same computer. `tools/release` refuses such a copy.
