<div align="center">

<img src="docs/images/banner.png" alt="BaoBao: a gentle panda that asks how you are feeling" width="100%">

# BaoBao · パンダのバオバオ

**🐼 An Android mood companion: check in with a panda, talk it through, then take a little break.**<br>
きょうの気分は、どうですか。

![Android](https://img.shields.io/badge/platform-Android%207%2B-3ddc84?style=for-the-badge&logo=android&logoColor=white)
![Offline](https://img.shields.io/badge/your%20data-stays%20on%20the%20phone-4f8a24?style=for-the-badge)

![Kotlin](https://img.shields.io/badge/Kotlin-2.0-7f52ff?logo=kotlin&logoColor=white)
![Room](https://img.shields.io/badge/Room-SQLite-003b57?logo=sqlite&logoColor=white)
![Material](https://img.shields.io/badge/Material-views-757575?logo=materialdesign&logoColor=white)
![Status: prototype](https://img.shields.io/badge/status-prototype-f2a7c3)

[About](#about) · [Features](#features) · [If you need help now](#if-you-need-help-now) · [How it works](#how-it-works) · [Build it](#build-it) · [Project structure](#project-structure)

</div>

---

## About

BaoBao is a panda who asks how you are. Pick one of five moods, follow a short conversation in a visual-novel style, and get a gentle pointer to support when hard days pile up. Between check-ins there is a claw machine, and a shop for outfits, backgrounds and music.

> [!IMPORTANT]
> BaoBao is a companion app, **not** therapy, diagnosis or emergency help. It does not replace a doctor, counsellor or someone you trust.

## Features

- 😊 **Mood check-ins:** happy, okay, sad, anxious or tired.
- 💬 **Branching conversations** with typed-out text and voice lines.
- 🌿 **Support when it matters:** if low moods keep coming back, BaoBao suggests professional help and opens a resources screen.
- 🧸 **Claw machine** with combos and rare prizes.
- 🛍️ **Shop** for BaoBao's outfits, backgrounds and background music.
- 👤 **Account or guest,** with a short tutorial.
- 📴 **No internet permission:** everything is stored in a database on the phone.

## If you need help now

If you are in danger or thinking about hurting yourself, contact your local emergency number or a crisis line in your country now, and tell someone near you.

The crisis contacts inside the app are **United States** services (988 and Crisis Text Line). Elsewhere, please use a local line.

## How it works

```mermaid
flowchart LR
  in["Sign in<br/>or continue as guest"] --> mood["Pick a mood"]
  mood --> talk["Conversation"]
  talk --> watch{"Hard days<br/>adding up?"}
  watch -->|yes| help["Support resources"]
  watch -->|no| play["Claw machine and shop"]
  help --> play
```

| Part | Choice |
|---|---|
| Language | Kotlin, plus a CMake C++ module |
| Screens | Android views with view binding and Material components |
| Storage | Room (SQLite) with coroutines |
| Versions | Android 7.0 (API 24) and newer, built against API 36 |

## Build it

1. Clone the repository and open it in Android Studio.
2. Let Gradle sync. Accept the offer to install the NDK and CMake if asked.
3. Plug in a phone with USB debugging on, then press **Run**.

The repository has no `gradlew` script, so build from Android Studio or your own Gradle installation.

## Project structure

```text
app/src/main/java/com/example/baobao/
  conversation/     the dialogue tree
  intervention/     when and how to suggest support
  games/            the claw machine
  database/         accounts, moods, purchases
  coreoperations/   shared screen behaviour
  audio/            music, effects, voice
  tutorial/         first-run guide
app/src/main/res/   art, layouts, sounds
```

The many other `.md` files at the top level are development notes kept from building it.

## Licence

No licence yet, so all rights are reserved. The art, voice and music are not licensed for reuse.

---

<div align="center">

🐼 <sub>Be kind to yourself today.</sub>

</div>
