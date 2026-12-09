# OiTube — Android TV MVP

Alternative YouTube client for Android TV, Google TV and TV boxes.

## Setup

1. Create a YouTube Data API v3 key in Google Cloud Console.
2. Restrict the key to Android apps and add the app package (`br.com.oitube`) plus its SHA-1 certificate fingerprint.
3. Set `youtubeDataApiKey=YOUR_KEY` in `gradle.properties`.
4. Open the project in Android Studio and run `assembleDebug`.

## Official playback

OiTube does not extract or intercept YouTube streams. Playback uses Android's official external intents so the YouTube app or browser handles the video and advertising rules.

## Limitations

- Account sign-in and private subscriptions are not included in the MVP.
- Channel membership and private playlists require OAuth and are outside this MVP.
- No direct embedded player or custom ad behavior is included.
- First build requires Android Studio and network access for Gradle dependencies.
