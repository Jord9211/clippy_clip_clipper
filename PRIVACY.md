# Privacy Policy

**Last Updated:** June 25, 2026

---

## 1. Overview

Clippy Clip Clipper ("the Service") is committed to protecting your privacy. This Privacy Policy explains how we collect, use, disclose, and safeguard your information when you use our automated video clipping service.

---

## 2. Information We Collect

### 2.1 API Credentials

When you configure the Service, you provide:
- **TikTok API Credentials** (Client Key, Client Secret, Access Token)
- **YouTube API Key** (if downloading IShowSpeed VODs)
- **Twitch API Credentials** (if clipping Twitch streams)

**How we use it:** Only to authenticate with these platforms on your behalf to download VODs and post clips.

**Storage:** Stored only locally in your `.env` file. We do not transmit, store, or log these credentials on external servers.

### 2.2 Operational Logs

The Service generates local logs containing:
- VOD download timestamps
- Detected moment timings
- Generated clip filenames
- TikTok upload success/failure status

**How we use it:** For debugging and monitoring pipeline performance.

**Storage:** Stored only locally in `/logs/` directory.

### 2.3 Streamer Data

The Service analyzes and processes:
- Public video streams (VODs)
- Audio/video metadata
- Publicly available creator information (names, channel URLs)

**How we use it:** Only to detect viral moments and generate clips.

---

## 3. Data Retention

- **Local files:** Stored on your machine indefinitely (you control deletion)
- **API credentials:** Never transmitted or stored externally
- **Logs:** Stored locally; you maintain deletion rights

---

## 4. Third-Party Services

The Service integrates with:

### TikTok
- **Purpose:** Post generated clips
- **Data shared:** Video files, titles, descriptions, hashtags
- **Privacy:** Governed by [TikTok Privacy Policy](https://www.tiktok.com/legal/privacy-policy)

### YouTube
- **Purpose:** Download IShowSpeed VODs
- **Data shared:** Channel ID, video metadata
- **Privacy:** Governed by [YouTube Privacy Policy](https://policies.google.com/privacy)

### Twitch
- **Purpose:** Download Kai Cenat VODs
- **Data shared:** Channel ID, VOD metadata
- **Privacy:** Governed by [Twitch Privacy Policy](https://www.twitch.tv/legal/privacy-notice)

---

## 5. Data Security

**Local Security:**
- All API credentials stored locally in `.env` (encrypted file)
- All generated clips stored locally on your system
- All logs stored locally without external transmission

**What we do NOT do:**
- We do not collect, transmit, or store your data on external servers
- We do not monitor, track, or log your activities
- We do not sell, trade, or rent your personal information
- We do not use cookies or tracking pixels
- We do not record API responses beyond local logging

---

## 6. Your Rights

You have the right to:
- **Access:** View all local files and logs on your machine
- **Delete:** Remove any local files, logs, or credentials
- **Modify:** Change API credentials or configuration at any time
- **Withdraw:** Stop using the Service immediately

---

## 7. Content Responsibility

The Service does not create, store, or control the content you clip or post. You are solely responsible for:
- Ensuring you have rights to clip streamer content
- Providing proper attribution
- Complying with platform policies
- Managing copyright claims or strikes

---

## 8. Changes to Privacy Policy

We may update this Privacy Policy at any time. Changes are effective immediately upon posting to the GitHub repository.

---

## 9. Contact

For privacy concerns or questions:
- Email: jord9211@gmail.com
- GitHub: https://github.com/yourusername/stream-clips
- Review source code: All code is open-source and auditable

---

## 10. Data Processing Agreement

### TikTok OAuth Integration
- **Provider:** TikTok Inc.
- **Purpose:** Authorization to post videos
- **Scope:** `video.publish`, `video.list`
- **Data:** Your TikTok account is not stored; only OAuth token is used
- **Duration:** Token valid until revoked

### YouTube API Integration
- **Provider:** Google LLC
- **Purpose:** Authorization to access public streams
- **Scope:** Read-only public data
- **Data:** No personal data collected
- **Duration:** API key valid indefinitely (revocable)

### Twitch API Integration
- **Provider:** Twitch Interactive, Inc.
- **Purpose:** Authorization to access public streams
- **Scope:** Public channel and VOD data
- **Data:** No personal data collected
- **Duration:** OAuth token valid until revoked

---

## 11. GDPR Compliance (if applicable)

If you are in the EU:
- **Legal Basis:** Legitimate interest (automated content creation)
- **Data Controller:** You (as the Service operator)
- **Data Processor:** Third-party platforms (TikTok, YouTube, Twitch)
- **Your Rights:** GDPR rights apply to third-party platforms; exercise those rights directly with them

---

## 12. CCPA Compliance (if applicable)

If you are in California:
- **Personal Information:** The Service collects no personal information from users
- **Sales:** No personal information is sold or shared for compensation
- **Opt-Out:** Not applicable (no personal data collection)

---

## Acknowledgment

By using Clippy Clip Clipper, you acknowledge that you have read and understood this Privacy Policy and consent to our privacy practices as described herein.

---

**Questions? Contact: jord9211@gmail.com**
