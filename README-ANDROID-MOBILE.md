# LiteParse Android APK project (phone-only workflow)

This is a source project, not a prebuilt APK. It is configured so GitHub Actions can compile the APK in the cloud. You do not need Termux, Android Studio, or a computer.

## Build from your Android phone

1. Download and extract this ZIP.
2. In Chrome, open GitHub and create a new **public or private** repository, for example `liteparse-android`.
3. Upload the extracted project files and folders to the repository. Make sure `.github/workflows/build-apk.yml` is included (GitHub's mobile upload UI may hide dot-folders; if so, create the workflow file in GitHub using **Add file → Create new file** and name it `.github/workflows/build-apk.yml`, then paste its contents from this ZIP).
4. Open the repository's **Actions** tab.
5. Select **Build LiteParse APK**, then **Run workflow**. A push to `main` also starts a build.
6. Wait for the green successful run. Open that run, scroll to **Artifacts**, and download `LiteParse-debug-apk`.
7. Extract the artifact ZIP on your phone, tap `app-debug.apk`, and allow installation from that source if Android asks.

## What is included
- Android WebView shell with Android's document picker for PDFs.
- LiteParse WASM bundled into the app by the GitHub build workflow.
- OCRia-nano-1.5 WASM OCR model loader.
- Markdown, text, and JSON output selection.
- Copy and text download controls.

## Important limitations / test status
- This project has not been built or tested on a physical Android device in this environment.
- First OCR use downloads model files from Hugging Face; internet is required then. Browser/WebView caching may retain them, but guaranteed offline OCR has not been configured.
- Hindi OCR depends on the world-script recognizer's language coverage and must be tested against your sample PDFs. OCR quality varies with scan quality.
- Very large PDFs can exceed phone memory. Test with a short PDF first.
- This is a debug APK workflow. A release APK should be signed with a private keystore before distribution.
- LiteParse's browser OCR path uses OCRia-nano; the browser build does not provide the native CLI's bundled Tesseract backend.

## Project references
LiteParse WASM README: https://github.com/run-llama/liteparse/blob/main/packages/wasm/README.md
LiteParse project: https://github.com/run-llama/liteparse
