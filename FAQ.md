# FAQ

**Does Fitora need an internet connection?**  
No. Core tracking, analytics, nutrition, and AI coaching work fully offline. The app only uses the network if you choose to download an AI model or connect to your own self-hosted server.

**Where is my data stored?**  
Locally on your device. You can export a ZIP backup, CSV, or PDF report at any time.

**Which AI model should I download?**  
On 4GB RAM devices choose `Qwen2.5-0.5B` (lightweight and faster). On 6GB+ RAM devices choose `Qwen2.5-1.5B` for deeper reasoning. The app recommends a model automatically based on total RAM.

**Why do I need to download the AI model again after upgrading from v1.0.0?**  
v1.0.1 corrected the stored GGUF filenames to match the actual Qwen2.5 model files. Download the model once in the new version.

**How do I move data from GymMane to Fitora?**  
Because the Android package changed from `com.gymmane.app` to `com.itamadersomajinc.fitora`, Android treats them as separate apps. Export a ZIP backup from GymMane and restore it in Fitora.

**Which APK should I install?**  
- `Fitora-arm64-v8a.apk` for most modern phones
- `Fitora-armeabi-v7a.apk` for older 32-bit devices
- `Fitora-x86_64.apk` for emulators and x86 devices

**How do I verify a download?**  
Every release includes `SHA256SUMS.txt`. Compare checksums against the downloaded APKs before installing.

**Is Fitora really free?**  
Yes. It is free and open source under GPL-3.0 with Additional Terms — no ads, no subscriptions, no accounts.

**Where can I request a feature or report a bug?**  
Open an issue on [GitHub Issues](https://github.com/mohammad-sheikh-shahinur-rahman/Fitora/issues). For larger changes, open an issue first to agree on the direction.
