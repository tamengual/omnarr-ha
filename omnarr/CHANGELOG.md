# Changelog

## 1.3.0

- Storyteller read-alongs can start earlier in the evening (from a time you pick) whenever an idle check you point it at says your computers are free. The regular window works as before. Off by default.

## 1.2.1

- Keep-looking now notices a book that arrived under a longer series title (e.g. "… - Dungeon Crawler Carl, Book 8") instead of downloading it again.
- Translated editions with no language word in the listing (e.g. an Italian subtitle) are skipped.

## 1.2.0

- The other half of a book: when a book is in only one format, Omnarr can keep looking for the other one (Settings → Book requests and read-alongs; off by default, with daily and open-search limits).
- Storyteller read-alongs can start themselves inside a time window you pick, one at a time (off by default).
- Keep-looking no longer re-downloads books it already got when the author name is garbled, and skips downloads labelled with a different volume number.

## 1.1.0

- Music: albums and DJ-style recordings from your Jellyfin music libraries, playable in Omnarr's audio player. Per-account "Music" switch, off by default (admins always have it). Recordings tagged "Unknown Album" (rekordbox) are separate mixes, not one album.

## 1.0.21

- Early build of the music feature; use 1.1.0.

## 1.0.20

- Fixed: wanted books with a short title ("1984", "Cosmos") grabbed textbooks, albums and comics, which piled up in your download client. A listing must now name the author or be just the title, and needs seeders.

## 1.0.19

- Fixed: the search bar could delete a space you'd just typed if you paused for a moment.

## 1.0.18

- "For you": series and franchises count once, clearer reasons, fewer box sets and companion books.

## 1.0.17

- One search button for books and movies & TV; book search finds authors (even misspelled ones from your library).

## 1.0.16

- "For you" learns the themes of your library (Open Library subjects, TMDB keywords), adds "More from authors you collect" and "Stories about what you love", and has a Your taste section in My account.

## 1.0.15

- Movie and TV requests: whoever asked is told when it's ready to watch, with a Watch button in Activity.
- Stalled Private downloads are replaced with another copy after 6 hours without progress.

## 1.0.14

- Fix: finished Private downloads are found in Stash and renamed reliably.

## 1.0.13

- Fix: the qBittorrent connection now signs in to qBittorrent 5.x.

## 1.0.12

- Optional: newly added big visual movies move to a 4K Radarr profile automatically.

## 1.0.10

- Activity explains each download in plain words with an arrival estimate, adds a Coming up calendar, and shows app health to admins.

## 1.0.9

- Private Find: a Get button on suggested scenes downloads each one in the background when a clear match turns up.

## 1.0.8

- Play Stash scenes and read adult comics inside Omnarr (Private only, never saved offline).

## 1.0.7

- Private downloads get their real details in Stash and a proper file name (through qBittorrent, so they keep seeding).

## 1.0.6

- Private Find: a Gay only switch and search by scene type (solo, group, DP, animated...).

## 1.0.5

- Private search offers "Find new scenes"; studios are recognised by any spelling or nickname.

## 1.0.4

- Private (admins): find new scenes by meaning instead of exact release names, and follow studios/performers so their new scenes download automatically.

## 1.0.3

- Fix: making your own BookBridge login works with BookBridge 7.8.

## 1.0.2

- People can make their own logins in Jellyfin, Audiobookshelf, Komga, Calibre-Web (with a Kobo sync address), Storyteller, RomM and BookBridge from "Use on your devices", linked to their Omnarr account.
- Admins see who's playing or reading what at the top of Activity.

## 1.0.1

- People can ask for private-network access from "Use on your devices"; when you approve, Omnarr creates a single-use Tailscale invite that shares just this machine (connect Tailscale in Settings → Connections).
- Optional comics folder for uploads: comic files go straight to your comics library, and comic EPUBs are repacked as CBZ.

## 1.0.0

- **Use on your devices:** a built-in help page for everyone you invite: install Omnarr on a phone, send books to a Kindle or Kobo, listen, and watch on a TV. Add your own notes and outside-app addresses in Settings → Help for your devices.
- Request books and comics straight from search when they aren't in your library.
- Plex support, ReadMeABook audiobook requests, and bring-your-own apps (custom library feed, request webhook, Python plug-ins).

## 0.5.6

- Audiobooks on phones reconnect after a pause or a dropped connection (earbuds out and back in, lock screen) instead of "playing" with no sound.
- The home-screen app no longer opens to a blank screen on a slow connection.

## 0.5.4

- Fixed: videos that need transcoding didn't play in current Chrome.

## 0.5.3

- Read-alongs: Storyteller books play with the sentence being read highlighted.
- "For you" suggestions on the home page, each with the reason it was picked.
- Save comics and ebooks for offline reading in the installed app.
- Link your own BookBridge login so the readers keep your place in sync.

## 0.4.0

- Read comics (Komga) and ebooks (Calibre EPUBs) in Omnarr, with everyone's place saved.
- Optional BookBridge position sync for the ebook reader.
- Comic issues titled only by number show as "Series #N"; audiobooks sort correctly in Continue.

## 0.3.4

- Comics you're reading in Komga show up in Continue.

## 0.3.3

- Request approvals: a "can ask" permission whose requests wait for an admin.
- Optional notifications (webhook for ntfy, Discord, Home Assistant or JSON; email per person).
- Add to Home Screen support with an app icon.
- 18+ Komga comics and Calibre books tagged NSFW only show in the PIN-locked private section.
- Security headers on every response.

## 0.3.1

- Omnarr keeps everyone's progress itself, so one Omnarr account is all anyone needs.
- Secure cookies over HTTPS, security headers, and a public address for invitation links.

## 0.3.0

- Accounts for everyone in your household. Each Home Assistant user gets their own Omnarr
  account automatically, and the first one becomes admin.
- Permissions per person: request downloads, save files to their device, upload, private section.
- Invitation links (copy, or email them), per-person progress, Save to device and uploads.
- `/share` is now mapped read-write so you can point uploads at a folder there. Omnarr
  only writes to the upload folders you set.

## 0.2.5

- Requested comics are fetched as comic archives and Komga is asked to rescan when they arrive.

## 0.2.4

- Request related books and comics in one click; Omnarr keeps looking until a good copy arrives.

## 0.2.3

- More accurate related-works matching (shows and movies match your library by id), and book lookups also try the subtitle.

## 0.2.2

- Related works for shows, movies, books and comics: the whole franchise, adaptations and source material, grouped and matched to your library.

## 0.2.1

- Built-in starter lists of well-known book→screen adaptations and shared universes (Middle-earth, the Cosmere, Dune…).
- Tested on a real Home Assistant OS install.

## 0.2.0

- First release as a Home Assistant add-on. Omnarr opens from the sidebar, and you're signed in through Home Assistant.
- Direct access on port 8765 is optional and uses Omnarr's own password. That password can only be set from inside Home Assistant, so nobody else can claim it first.
- Read-only access to `/media`, `/share` and other add-ons' config folders, for Calibre, Storyteller and BookBridge libraries kept on this machine.

Full app changelog: https://github.com/tamengual/omnarr/blob/main/CHANGELOG.md
