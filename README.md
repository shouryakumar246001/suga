# AI Sign Language Toolkit

A single-page browser demo for exploring webcam gesture recognition and text- or speech-to-sign output.

## Features

- **Gesture to text:** uses MediaPipe Hands and a webcam to identify a small set of basic gestures with landmark-based heuristics.
- **Text to sign:** displays a sign image for each supported letter in typed text.
- **Speech to sign:** uses the browser's Web Speech API to transcribe speech and display letter images; browser support varies.
- **Translation history:** includes optional Firebase Authentication and Cloud Firestore integration.

This is an educational prototype, not a complete sign-language translator. Gesture recognition is limited to a few heuristics, and text or speech output spells words letter by letter.

## Run locally

Serve the repository root over localhost:

```sh
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in a supported browser and allow camera access to try gesture recognition. The page loads MediaPipe, Tailwind CSS, fonts, and sign images from external services.

Speech input depends on browser Web Speech API support. The Firebase history feature expects the hosting environment to inject `__firebase_config` (and optionally `__app_id` and `__initial_auth_token`); a plain local static server does not provide that configuration.
