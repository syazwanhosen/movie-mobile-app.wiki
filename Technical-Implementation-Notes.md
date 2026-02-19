# Why I Chose React Native & Expo

## Overview

For this project, I chose **React Native** with **Expo** (managed workflow) to build a cross-platform mobile app that runs on both iOS and Android from a single codebase.

---

## Why React Native

I went with React Native because I'm already comfortable with React and TypeScript, so there wasn't a big learning curve. It also lets me write one codebase instead of maintaining separate iOS and Android projects, which makes sense for a project of this scope.

It renders real native components (not a WebView), so the app feels native on both platforms without having to write platform-specific code for most things.

---

## Why Expo

Expo makes the React Native development experience much smoother. Instead of setting up Xcode and Android Studio build pipelines manually, I can use:

- **Expo Go** – for quick development and testing on a real device
- **EAS Build** – to generate proper `.ipa` and `.apk` builds without needing a Mac for iOS
- **expo-router** – file-based navigation that works similarly to Next.js, which felt familiar

The managed workflow also gives me pre-built modules for common native features like camera, notifications, and secure storage, so I don't have to write or link native code manually.

---

## Assumptions I Made

- The app doesn't need any deeply custom native modules that fall outside what Expo's SDK provides
- A managed workflow is enough for the scope of this assessment — if the project grew, I'd consider ejecting to a bare workflow for more control
- I'm using **expo-router** for navigation since it keeps the folder structure clean and routing predictable

---

## Trade-offs I Acknowledged

- Expo's managed workflow has some limitations — if I needed something very custom at the native level, I'd have to eject, which adds complexity
- React Native can have a steeper debugging experience when issues cross the JS and native boundary
- Bundle size is larger compared to a fully native app

---
