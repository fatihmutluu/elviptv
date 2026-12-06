# Privacy & Security Architecture

ELV IPTV is built around a strict **local-first, zero-knowledge** security model.

## Core Guarantees

1. **Zero Ads & Zero Tracking SDKs:** ELV IPTV ships with no advertising networks, no behavioral analytics SDKs, and no third-party data brokers.
2. **100% Local Guest Mode:** Users can run the entire app without creating an account or contacting the sync service.
3. **Zero-Knowledge End-to-End Encrypted Sync (E2EE):** When optional cross-device sync is enabled, sensitive user state is encrypted strictly on your device before transmission.
4. **Credential Isolation:** Provider credentials never enter the local catalog database. Stream URLs are constructed in memory at playback time only.

## How E2EE Sync Works

- **Symmetric Vault Encryption:** User snapshots (source definitions, profiles, Continue Watching progress, favorites, custom lists, and preferences) are encrypted locally with **`AES-256-GCM`**.
- **Key Exchange & TV Pairing:** Device-to-device key exchange uses **`X25519`** with QR code or 8-digit short-code verification so you never type passwords on a TV remote.
- **Server Blindness:** The sync relay (`sync.elviptv.com`) stores only authenticated ciphertext blobs and cannot inspect your playlists, portal URLs, or watch history.

## On-Device Intelligence

- **Offline Search:** Hybrid full-text and fuzzy search across 100,000+ catalog items runs locally on-device with zero search queries sent to any server.
- **On-Device Recommendations:** Movie and Series recommendations compute locally in under 10 ms from your profile's watch history, favorites, and likes.

## Legal Policies

- Privacy Policy: [https://elviptv.com/privacy](https://elviptv.com/privacy)
- Terms of Use: [https://elviptv.com/terms](https://elviptv.com/terms)
- Vulnerability Reporting: See [SECURITY.md](../SECURITY.md)
