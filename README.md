# Talaffuz Lab

Uzbek-language English pronunciation practice website.

## Features
- Five guided beginner English sentences with Uzbek translations and pronunciation tips.
- Listen to a US English sample using browser text-to-speech.
- Speak into your microphone and compare the browser's recognized transcript with the target sentence.
- Approximate word-sequence match percentage, practice count, best match, weekly activity, and streak.
- Progress is saved locally in the current browser using localStorage. No account or backend is required.

## Run locally
Open `index.html` in a modern browser. For microphone recognition, use HTTPS or localhost and allow microphone access. Google Chrome desktop is recommended.

## Publish on GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Set **Build and deployment → Source** to **GitHub Actions**.
3. The workflow at `.github/workflows/pages.yml` deploys the site when changes are pushed to `main`.
4. After the workflow succeeds, use the Pages URL shown in **Settings → Pages**.

## Important limitations
The percentage is a comparison of the speech-recognition transcript with the lesson sentence. It is not a phoneme-level pronunciation score and can be affected by accent, background noise, microphone quality, browser support, and the speech-recognition service. Speech recognition may require an internet connection. Audio is not saved by this website; progress statistics stay in the browser on that device.
