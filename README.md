# LoomDive Releases

Public **APK-only** distribution for **LoomDive** (Android AI phone-control agent).

No source code, keystores, or credentials are published in this repository.

## Latest Release — v4.3.0

- **Direct APK download:** [LoomDive-4.3.0.apk](https://github.com/r8235420219-lgtm/loomdive-releases/releases/latest/download/LoomDive-4.3.0.apk)
- **Release page:** [LoomDive v4.3.0](https://github.com/r8235420219-lgtm/loomdive-releases/releases/tag/v4.3.0)
- **Size:** `64,072,863` bytes (`versionCode 12`, `minSdk 30`, `targetSdk 35`)
- **SHA-256:** `4aec4d556629f287ae05cc7accb7c9dcbb9a660365e4df45658040538fb82223`
- **Signing cert SHA-256:** `d0daa7d60f0a4395301d4967ffc0ae54d8551d6d4abc27cf10575a66df0d4b86`

## Quick Setup for OpenAI-Compatible Providers (e.g. Groq)

1. Open **Settings → 1 · AI & OpenAI-Compatible Endpoint**.
2. Tap **Groq** preset (or choose **Custom OpenAI-compatible**).
3. Base URL: `https://api.groq.com/openai/v1`
4. Model ID: `openai/gpt-oss-120b` (text-only — turn off **Send screenshots** for fastest replies).
5. Enter your own API key, tap **Save**, then **Test Key**.

## Voice Verification (No Speakers Needed)

Open **Settings → 2 · Voice & Audio → Test Voice (TTS WAV)** to synthesize a WAV via Android TTS and run on-device Silero VAD scoring.

## Verify Checksum

```bash
sha256sum -c SHA256SUMS.txt
```
