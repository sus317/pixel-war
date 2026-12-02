# ⚔️ Pixel War

<p align="center">
  <strong>A pixel art wave-survival adventure.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Web-blue" alt="Web" />
  <img src="https://img.shields.io/badge/Windows-Supported-green" alt="Windows" />
  <img src="https://img.shields.io/badge/macOS-Supported-black?logo=apple" alt="macOS" />
  <img src="https://img.shields.io/badge/iOS-Beta-orange?logo=apple" alt="iOS Beta" />
  <img src="https://img.shields.io/badge/Android-Beta-orange?logo=android" alt="Android Beta" />
  <img src="https://img.shields.io/badge/License-MIT-green" alt="MIT License" />
</p>

**Pixel War** is a pixel art wave-survival game where you play as a powerful mage fighting against increasingly dangerous enemies.

Explore different biomes, unlock magical abilities, survive random events and defeat powerful bosses every 5 waves.

Can you survive all 25 waves and defeat the final boss?

## 🎮 Play the Game

| Platform | How to Play |
|---|---|
| 🌐 Online | [Play Pixel War](https://sus317.github.io/pixel-war/) |
| 🧪 Debug | [Open Debug Version](https://sus317.github.io/pixel-war/debug.html) |
| 💻 Windows / macOS | Download the repository and open `index.html` in a browser |
| 🖥️ Windows App | Download the `.exe` from [Releases](https://github.com/sus317/pixel-war/releases) |
| 🍎 macOS App | Download the `.dmg` from [Releases](https://github.com/sus317/pixel-war/releases) |
| 📱 iPhone | Experimental beta support |
| 🤖 Android | Experimental beta support |

**Mobile support is currently in beta.**

The iPhone and Android versions may have bugs, control issues, performance problems or compatibility limitations depending on the device and browser.

The desktop and browser versions are the main supported versions.

## 🕹️ Controls

### Keyboard and Mouse

| Action | Key |
|---|---|
| Move | A / D |
| Jump (Double Jump) | Space / W |
| Dash | Shift |
| Fire | Left Click / J |
| Slash | C |
| Lightning | Right Click / K |
| Shield | Q |
| Black Hole | E |
| Ice | R |
| Holy Light | F |
| Poison | T |
| Beam | G |
| Fire | V |
| Pause | P / Esc |
| Fullscreen | Click ⛶ |

### 🎮 Gamepad

Supports Xbox, PlayStation and Switch Pro controllers.

| Action | Button |
|---|---|
| Move / Aim | Left Stick / Right Stick |
| Jump | A |
| Fire | X / RT |
| Dash / Slash | L1 / R1 |
| Lightning | LT |
| Shield / Black Hole | B / Y |
| Ice / Holy Light / Poison / Fire | D-pad |
| Beam | L3 |
| Pause | Start |

Press any controller button to activate gamepad mode.

The game automatically pauses if you disconnect your controller or switch browser tabs.

### 📱 Mobile Controls (Beta)

Pixel War has experimental support for iPhone and Android devices.

Mobile support is still under development and may cause:

- Touch control problems.
- Unexpected gameplay behavior.
- Performance drops on some devices.
- Screen scaling and layout issues.
- Compatibility problems with certain browsers.

**Please consider mobile support experimental and expect bugs.**

## ✨ Features

- ⚔️ Wave-based survival gameplay.
- 🌲 Five unique biomes.
- 👹 Powerful bosses every 5 waves.
- ❤️ Checkpoints at every boss and new biome.
- ⚡ Multiple magical abilities.
- 🌩️ Random environmental events.
- 🎵 Biome-specific music and sound effects.
- 🎮 Gamepad support.
- 🏆 Best score saved in the browser.
- 🌍 English and Italian languages.
- 🌌 Final boss phase after wave 25.

## 🌍 Biomes

Explore five different environments, each with its own enemies, projectiles and atmosphere.

- 🌲 Forest
- ❄️ Tundra
- 🐸 Swamp
- 🍂 Autumn
- 🌋 Volcano

Each biome introduces different challenges and enemies.

## 👹 Bosses and Enemies

Fight different types of enemies:

- Slimes
- Bats
- Shooters
- Brutes
- Elite enemies

Defeat powerful bosses to progress through the biomes.

The final boss phase begins after wave 25 and includes:

- Two health bars.
- Giant golden laser rings.
- Powerful attacks.
- Supporting enemies.

## ⚡ Magical Powers

Unlock new abilities as you progress:

| Power | Unlock |
|---|---|
| Lightning | Wave 1 |
| Shield | Wave 2 |
| Black Hole | Wave 3 |
| Ice | Wave 4 |
| Holy Light | Wave 6 |
| Poison | Wave 7 |
| Beam | Wave 8 |
| Fire | Wave 9 |

## 🌩️ Random Events

Survive unpredictable events that can change the battlefield:

- ☄️ Meteor Shower
- ⚡ Lightning Storm
- 🌑 Blood Moon

## 🎵 Music and Audio

- Different music for each biome and boss.
- Sound effects for attacks and abilities.
- Select your own MP3 file using the ♪ button.
- Restore the original soundtrack using the ↺ button.
- Mute or unmute audio with the speaker button.

## 🛠️ Development

The game is built using HTML, CSS and JavaScript.

The main game is contained in `index.html`.

The debug version is available in `debug.html`.

### Debug Controls

- **F6:** Jump to wave 25.
- **F7:** Start the final boss.

### Requirements

Node.js 20+ is only required for building the desktop applications.

```bash
npm install
npm start
```

To build a desktop application:

```bash
npm run dist
```

The generated installers will be placed in the `dist/` folder.

## 📦 GitHub Pages

Play online:

https://sus317.github.io/pixel-war/

To publish the game using GitHub Pages:

1. Open repository Settings.
2. Go to Pages.
3. Select GitHub Actions under Build and deployment.
4. Push your changes.

## 🚀 Releases

Download the latest desktop versions:

[GitHub Releases](https://github.com/sus317/pixel-war/releases)

Available desktop formats:

- Windows: `.exe`
- macOS: `.dmg`

The applications are not signed with a paid developer certificate, so Windows or macOS may display security warnings when opening them.

## 🔒 Privacy

The game saves your best score in your browser.

Background music can be selected locally from your device.

No external AI API or account is required to play.

## 📜 Credits and Licenses

### Game

Created by **sus317**.

Released under the MIT License. See the `LICENSE` file.

### Visual Effects

Visual effects are based on [Pixel Art VFX by Sprite Fusion](https://www.spritefusion.com/pixel-art-vfx), created by Hugo Duprez.

Licensed under MIT.

See `THIRD_PARTY_NOTICES.md` for details.

### Sound Effects

8-Bit Sound Effect Pack Vol. 001 by Deva / @Shades.

Licensed under CC0.

See `audio/CREDITS.txt`.

The player explosion MP3 was supplied by the project owner.

---

<p align="center">
  Made with ❤️ by sus317.
</p>
