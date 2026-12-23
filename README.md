# LoomDive Releases

Public **APK-only** distribution for **LoomDive** (Android AI phone-control agent).

No source code, keystores, or credentials are published in this repository.

## Latest Release — v5.0.0

- **Direct APK download:** [LoomDive-5.0.0.apk](https://github.com/r8235420219-lgtm/loomdive-releases/releases/latest/download/LoomDive-5.0.0.apk)
- **Release page:** [LoomDive v5.0.0](https://github.com/r8235420219-lgtm/loomdive-releases/releases/tag/v5.0.0)
- **Size:** `64,089,543` bytes (`versionCode 13`, `minSdk 30`, `targetSdk 35`)
- **SHA-256:** `c479dacce11b87a4ddc4c622e4fd84c5593aed6f02d8f4aa0f9972f44e286cfb`
- **Signing cert SHA-256:** `d0daa7d60f0a4395301d4967ffc0ae54d8551d6d4abc27cf10575a66df0d4b86`

## Quick Setup (Fast 25-Step Control)

1. Turn on **Accessibility** in **Settings → 4 · Android Powers**.
2. Switch the top mode pill from **Dry run** to **Act** (tap **Switch to Act**).
3. In **Settings → 1 · AI & OpenAI-Compatible Endpoint**, tap **Groq** (sets `https://api.groq.com/openai/v1` and `openai/gpt-oss-120b`), paste your API key, tap **Save**, then **Test Key**.
4. Optionally turn off **Send screenshots** for ultra-fast text-only streaming on `openai/gpt-oss-120b`.
5. Max AI steps defaults to **25** (configurable `1–50` in **Settings → 3 · Behavior & Safety**).

## Verify Checksum

```bash
sha256sum -c SHA256SUMS.txt
```
