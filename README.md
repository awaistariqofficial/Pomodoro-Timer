# Pomodoro Timer

A minimalist Pomodoro timer for Android tablets. Start a focus session and a tomato plant starts growing. Finish the full 25 minutes and the tomato ripens. Give up early and the stem snaps, the tomato falls, and the plant collapses.

<img width="1200" height="1920" alt="image" src="https://github.com/user-attachments/assets/7394f7a5-c846-4c18-a9be-28800fb96256" />
<img width="999" height="1599" alt="image" src="https://github.com/user-attachments/assets/f2639314-4bed-415e-9fa7-9f5fbcdc12bc" />
<img width="1200" height="1920" alt="image" src="https://github.com/user-attachments/assets/66c025de-0b86-4f93-988c-429247843354" />
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/04d79b23-f11d-45eb-a99f-19d9c083e462" />
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/f021c08f-c77b-4932-a867-b08f5b3ca873" />


## Download

Get the latest APK from the https://github.com/awaistariqofficial/Pomodoro-Timer and install it on your Android tablet.

### Install

1. Download `pomodoro-timer.apk` to your tablet.
2. Open the file. If Android asks, allow installs from your browser or file manager (Settings > Apps > Special access > Install unknown apps).
3. Tap Install, then open the app.

On Android 13 and above, the app asks for notification permission so it can show the running timer.

Requires Android 8.0 (API 26) or newer. Designed for tablets in landscape. It also works on phones in portrait (vertical) orientation.

## Features

### Focus with a living plant
- A flat vector tomato plant with one tomato hanging from a short stem.
- The tomato grows and changes color through the session, from pale green to yellow, orange and finally red.
- Completing a session ripens the tomato with a small pop animation.
- Giving up snaps the stem. The tomato falls and bounces, and the plant wilts before resetting to a seedling.
- Gentle idle sway on the leaves and tomato. Reduced-motion settings are respected.

### Timer
- Focus, Short Break and Long Break modes (25 / 5 / 15 minutes by default).
- Start, Pause, Resume, Reset, Give Up and Skip controls.
- Counter for sessions completed today, with a long break after every 4 sessions.
- Accurate in the background and with the screen off, with an ongoing notification showing the time left.
- Chime and vibration when a session ends.

### Settings
- Custom lengths for focus, short break and long break.
- Sessions before a long break.
- Auto-start next session.
- Sound and vibration toggles.
- Keep screen on.
- Light, dark or system theme.

### Design
- Clean, modern SaaS look: lots of whitespace, subtle borders, rounded corners and one tomato-red accent.
- Two-pane layout in landscape, stacked layout in portrait.
- Large touch targets, content descriptions and support for large font sizes.

## How sessions are counted

Only completed focus sessions count toward your daily total. Giving up or resetting does not add to it.

## Privacy

No accounts, no ads, no analytics and no internet access. Settings and your daily session count are stored only on your device.

## Built with

Kotlin, Jetpack Compose and Material 3. The plant is drawn entirely in Compose Canvas.

## Roadmap

- Optional strict mode: fail the session if the app is left in the background.
- Home screen widget.
- Additional plants.
