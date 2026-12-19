# AI Models

Fitora's AI coach runs entirely on-device using quantized **GGUF** models with a native `llama.cpp` runner. No cloud endpoint, API key, or account is involved.

## Models

| Model | Best for | Approx. size | Download URL |
| --- | --- | --- | --- |
| `Qwen2.5-0.5B` | Devices with less RAM (below 5.5 GB total RAM) | ~0.4 GB | `https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct-GGUF/resolve/main/qwen2.5-0.5b-instruct-q4_k_m.gguf` |
| `Qwen2.5-1.5B` | Devices with 6 GB+ RAM (deeper reasoning) | ~1 GB | `https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct-GGUF/resolve/main/qwen2.5-1.5b-instruct-q4_k_m.gguf` |

Both use the `Q4_K_M` quantization format.

## Device Storage

Models are stored in the app's private files directory:

```text
<app files dir>/models/qwen2.5-0.5b-instruct-q4_k_m.gguf
<app files dir>/models/qwen2.5-1.5b-instruct-q4_k_m.gguf
```

A model is considered available when the file exists and is larger than 100 MB (`AiCoachEngine.isModelAvailable`).

## Recommendation Logic

`AiCoachEngine.recommendedModel` reads total device RAM:

- **5.5 GB or more** → `Qwen2.5-1.5B`
- **Less than 5.5 GB** → `Qwen2.5-0.5B`

Users can switch models manually from the in-app **Model Manager**.

## Download Flow

1. Tap **Start Download** in the AI Coach screen.
2. Dart (`AiCoachService.downloadModel`) resolves the Hugging Face URL and calls the Android `fitora/ai_coach` MethodChannel.
3. Kotlin (`AiCoachEngine.startBackgroundDownload`) enqueues an Android `DownloadManager` request with a visible completion notification.
4. Dart polls `getDownloadProgress` to update the progress bar.
5. Once the GGUF file is saved, `generateStream` loads the model with `llama.cpp` and streams tokens back to Flutter.

## Inference and Privacy

- Inference runs on a background executor, keeping the UI responsive.
- Prompts are grounded with on-device context from `AiContextBuilder` (workout history, streak, body stats, exercise catalog).
- Tokens stream to Flutter via `onToken` callbacks.
- Generation can be cancelled at any time (`cancelGeneration`).
- Without a downloaded model, Fitora falls back to a built-in offline responder.

## Verification and Troubleshooting

- Verify downloaded files against checksums published by the model owner on Hugging Face before copying them to the app.
- Models are fetched directly from `huggingface.co`; on restricted networks, download the GGUF file on another device and transfer it manually.
- Users upgrading from v1.0.0 must re-download the model once because stored filenames were corrected to match the actual GGUF files.

## Contributor Notes

- Default model identifiers live in `lib/services/ai_coach_service.dart`, `android/app/src/main/kotlin/com/itamadersomajinc/fitora/AiCoachEngine.kt`, and `MainActivity.kt`. Keep Dart and Kotlin in sync.
- User-facing model labels live in the `aiCoachModel*` ARB keys.
- Full documentation: [docs/AI_MODELS.md](https://github.com/mohammad-sheikh-shahinur-rahman/Fitora/blob/main/docs/AI_MODELS.md).
