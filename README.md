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

## What comes next

The playback work continues as a bell and announcement player for schools, places of worship and small shops.

- Plan the week once, with special days, Ramadan hours and quiet times for prayer
- Keeps ringing with no internet, and recovers after a power cut
- Runs on a Raspberry Pi
- Shows what really played, and when

![Design of the bell player, with sample data](screenshots/bells.png)

*A design with sample data. It is not built yet.*

If you look after bells or announcements somewhere, [open an issue](https://github.com/jasimameen/Leske_Player/issues) and tell me how you do it now.
