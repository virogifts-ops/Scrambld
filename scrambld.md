# Scrambld

Standalone phone-friendly app. Open `index.html` on a secure HTTPS host for voice mode; Type mode also works without microphone permissions.

The deployed entry point is `index.html`. The standalone copy is `scrambld.html`.

- Type mode keeps the leading 07 and shows a different random digit for every digit after it.
- Voice mode: hold the button and say a number; it is shown scrambled after 07, like Type mode. It uses the browser's speech recognition, so the audio may be processed by the browser maker (Apple on iPhone).
- The app does not store the number or the audio.
