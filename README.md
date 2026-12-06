# ELV IPTV

**Free cross-platform media player for M3U, M3U8, Xtream Codes, Stalker portals, and XMLTV EPG — with zero ads, zero subscriptions, and zero-knowledge encrypted sync.**

[![Website](https://img.shields.io/badge/Website-elviptv.com-0ea5e9?style=flat-square)](https://elviptv.com)
[![Price](https://img.shields.io/badge/Price-100%25%20Free%20Forever-10b981?style=flat-square)](https://elviptv.com/faq)
[![License](https://img.shields.io/badge/Distribution-Proprietary%20Freeware-64748b?style=flat-square)](https://elviptv.com/terms)
[![Privacy](https://img.shields.io/badge/Sync-E2EE%20AES--256--GCM-6366f1?style=flat-square)](docs/PRIVACY_AND_SECURITY.md)

> **Official Public Documentation & Issue Tracker:** This repository hosts public documentation, FAQs, release notes, and community bug reports for **ELV IPTV**. ELV IPTV is proprietary freeware distributed exclusively through official app stores; application source code is maintained privately.

---

## Important Legal Notice

ELV IPTV is a neutral, bring-your-own-playlist media player utility only. **It does not host, provide, include, or sell any TV channels, movies, series, playlists, or subscriptions.** Users must supply their own legal M3U/M3U8 playlists, Xtream Codes credentials, or Stalker portal URLs.

---

## What Is ELV IPTV?

ELV IPTV is a free, cross-platform media player designed for living-room TVs, phones, tablets, and desktop computers. It plays your own M3U/M3U8 playlists, Xtream Codes servers, and Stalker/Ministra portals with native hardware playback, an optional Cinema catalog view (**ELV Mode**), and on-device end-to-end encrypted sync.

Every feature is **100% free forever** with zero ads, zero paywalls, zero watermarks, and zero tracking SDKs.

---

## Supported Platforms

| Platform | Devices & Requirements | Guide |
| :--- | :--- | :--- |
| **Apple TV** | Apple TV HD & Apple TV 4K (tvOS 15+) with Siri Remote focus | [elviptv.com/apple-tv](https://elviptv.com/apple-tv) |
| **iPhone & iPad** | iOS & iPadOS 15+ with touch UI, PiP, and offline downloads | [elviptv.com/ios](https://elviptv.com/ios) |
| **Mac** | macOS (Apple Silicon & Intel) desktop experience | [elviptv.com/macos](https://elviptv.com/macos) |
| **Android TV & Android** | Android TV, Google TV, Android phones & tablets | [elviptv.com/android-tv](https://elviptv.com/android-tv) |
| **Amazon Fire TV** | Fire TV & Fire TV Stick (runs smoothly on 1 GB RAM sticks) | [elviptv.com/fire-tv](https://elviptv.com/fire-tv) |
| **Windows** | Windows 10 & Windows 11 (x64) native desktop player | [elviptv.com/windows](https://elviptv.com/windows) |

Official app store links are published on [elviptv.com](https://elviptv.com) as each storefront completes review.

---

## Supported Formats & Auto-Repair Parsers

ELV IPTV uses resilient streaming parsers built for large libraries (100,000+ items) and low-memory TV hardware:

- **M3U & M3U8 Playlists:** Plain text and `.gz` compressed playlists, remote URLs, and local files.
- **Xtream Codes API:** Live TV, Movies (VOD), Series with full season/episode structure, and EPG feeds.
- **Stalker / Ministra Portals:** Portal authentication, Live TV, VOD, Series, and EPG support.
- **XMLTV EPG:** Plain XML and `.gz` compressed program guides with automatic timezone and encoding repair.
- **Automatic Data Repair:** Fixes malformed XML/JSON, broken quotes, legacy character encodings (`UTF-8/16/32`, `Windows-1254/1256/1251/1252`, `ISO-8859`), and garbled subtitles automatically.

---

## Core Features (100% Free)

### Cinema Quietude Interface & Accessibility
- Six built-in visual themes, **WCAG AAA High Contrast** mode, and dyslexia-friendly typography.
- Responsive D-pad remote focus for living-room TVs with zero-blink screen prewarming.
- Instant offline hybrid search across 100,000+ titles by name, year, actor, genre, or rating with typo tolerance.

### Optional ELV Mode
Turn **ELV Mode** on or off at any time without modifying your original provider data:
- **Weekly Trending & Popular:** Browse global weekly charts filtered strictly to playable titles in your own library.
- **Verified Metadata:** Real posters, 16:9 backdrops, localized synopses, community ratings, clickable cast and director pages, franchise strips, ad-free trailers, and In-Player X-Ray.
- **Clean Genres & Title Repair:** Browse structured cinema genres instead of messy raw folders, with seven title display formats.
- **Smart Version Merging & Fake-4K Detection:** Merge duplicate 4K HDR, FHD, HD, and HEVC copies into one card, flag fake 4K streams, and demote dead links automatically.
- **On-Device Recommendations:** Sub-10ms Movie and Series suggestions tailored locally to your Likes, Favorites, and watch history.
- **Custom Lists & Live TV Cleanup:** Unlimited collections and live favorite folders, channel tag cleanup, and automatic backup-stream failover on drops.

### Zero-Knowledge E2EE Sync & Family Profiles
- **End-to-End Encrypted Sync (E2EE):** Encrypts playlists, profiles, Continue Watching, favorites, custom lists, and EPG metadata on-device with `AES-256-GCM` + `X25519` before leaving your device. See [Privacy & Security](docs/PRIVACY_AND_SECURITY.md).
- **Instant TV Pairing:** Connect TVs with a QR code or 8-digit code without typing on a remote.
- **100% Local Guest Mode:** Use ELV IPTV offline/locally without creating an account.
- **Family Profiles & Kids Mode:** Pick a profile at launch, lock Kids Mode with a PIN, filter adult keywords, and control source visibility per profile.

### Playback, Live TV, Audio & Subtitles
- **Video & Live TV:** 4K HDR, Dolby Vision, Live TV Favorites split screen, XMLTV EPG grid, Catch-Up, Timeshift, Multi-View, Picture-in-Picture (PiP), and unlimited offline VOD downloads.
- **Stream Reliability:** Single-connection safety, multi-step stream recovery, and black-screen protection.
- **Audio, Subtitles & Speed:** 0.5x–2x playback speed, hold-to-2x, automatic subtitles on skip-back, Dialogue Boost, external and dual subtitles, and A/V sync offset.

---

## Supported Languages (10)

ELV IPTV and [elviptv.com](https://elviptv.com) are available in 10 languages, including full right-to-left (RTL) Arabic support:

| Language | Website |
| :--- | :--- |
| English | [elviptv.com](https://elviptv.com/) |
| Türkçe | [elviptv.com/tr/](https://elviptv.com/tr/) |
| Español | [elviptv.com/es/](https://elviptv.com/es/) |
| Português | [elviptv.com/pt/](https://elviptv.com/pt/) |
| Deutsch | [elviptv.com/de/](https://elviptv.com/de/) |
| Français | [elviptv.com/fr/](https://elviptv.com/fr/) |
| Italiano | [elviptv.com/it/](https://elviptv.com/it/) |
| Nederlands | [elviptv.com/nl/](https://elviptv.com/nl/) |
| العربية | [elviptv.com/ar/](https://elviptv.com/ar/) |
| Polski | [elviptv.com/pl/](https://elviptv.com/pl/) |

---

## Documentation & Community

- **Frequently Asked Questions:** [docs/FAQ.md](docs/FAQ.md) · [elviptv.com/faq](https://elviptv.com/faq)
- **Privacy & E2EE Security Architecture:** [docs/PRIVACY_AND_SECURITY.md](docs/PRIVACY_AND_SECURITY.md)
- **Release Changelog:** [docs/CHANGELOG.md](docs/CHANGELOG.md)
- **Bug Reports & Feature Requests:** [Open an Issue](https://github.com/fatihmutluu/elviptv/issues/new/choose)
- **Support & Legal Pages:** [Support](https://elviptv.com/support) · [Privacy Policy](https://elviptv.com/privacy) · [Terms of Use](https://elviptv.com/terms)
