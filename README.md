# Pronunciation Lab

A small browser-based English pronunciation practice app.

## Run locally
Open `index.html` in Google Chrome or another modern browser.

## Publish with GitHub Pages
1. Open this repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **GitHub Actions** as the source.
4. The workflow in `.github/workflows/pages.yml` will publish the site after a push to `main`.
5. Open the Pages URL shown in **Settings → Pages**.

## Features
- Listen to the entered English text using browser text-to-speech.
- Use the microphone to transcribe speech (Chrome support recommended).
- Compare the recognized sentence with the target text.

## Notes
- Microphone access requires browser permission and a secure context (HTTPS, such as GitHub Pages, or localhost).
- Speech recognition availability depends on the browser and language services.
- This is a front-end prototype. It does not use an AI pronunciation-scoring model or store recordings.
