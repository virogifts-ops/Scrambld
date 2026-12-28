# Scrambld

Standalone phone-friendly app. Open `index.html` on a secure HTTPS host for voice mode; Type mode also works without microphone permissions.

The deployed entry point is `index.html`. The standalone copy is `scrambld.html`.

- Type mode keeps the leading 07 and shows a different random digit for every digit after it.
- Voice mode listens for speech while the button is held, then interrupts and displays a 90-second pause screen.
- The app does not store or transmit the entered number or microphone audio.
