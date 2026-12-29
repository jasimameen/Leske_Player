# Leske Player

A music player for the songs on your phone, built with Flutter.

![Leske Player screens](https://user-images.githubusercontent.com/89957373/205718641-f6958b50-3837-4a4b-8a1f-b279d56c78da.png)

## Features

- Finds the songs on the device, with their cover art
- Play, pause, seek, next and previous
- A mini player and a playlist page

## Built with

`just_audio` for playback, `on_audio_query` for the library, BLoC for state, and clean-architecture layers in [`lib/features/music_player`](lib/features/music_player).

## Run it

```bash
flutter pub get
flutter run
```
