# Fractured Time

A mod for Minecraft Java Edition 26.3. Time is broken: travel between the Dawn, the Present and the Dusk of the very same world, change what
happened, and come home to what it did. The people you meet have families, memories and minds of their own, and can really talk with you.

**Download: [fracturedtime-1.0.0.jar](https://github.com/lowkeyjojo/Fractured-Time/raw/main/fracturedtime-1.0.0.jar)** (no account needed). Then follow the steps below.

# Installing it

Works the same on **macOS, Windows and Linux**: the mod is one `.jar` file, and there is no separate version for each system.
Follow the steps in order. It takes about 15 minutes, most of it downloads.

| You need | Exactly |
|---|---|
| Minecraft | **Java Edition 26.3**, bought, with the official Minecraft Launcher (Bedrock Edition does not work) |
| NeoForge | **26.3.0.76** or a later 26.3 build |
| Java | **25**, only to run the NeoForge installer. The launcher brings its own for playing |
| Memory | 8 GB in the computer at the least, 16 GB better |
| This mod | `fracturedtime-1.0.0.jar`, about 75 MB |
| For people who really talk | [Ollama](https://ollama.com/download) and one local AI model, 2.5 or 9.6 GB: **step 8** |

No other mods are needed.

## 1. Get the mod file

**In a web browser:** [download fracturedtime-1.0.0.jar](https://github.com/lowkeyjojo/Fractured-Time/raw/main/fracturedtime-1.0.0.jar).

**In a terminal:**

```bash
curl -L -O https://github.com/lowkeyjojo/Fractured-Time/raw/main/fracturedtime-1.0.0.jar
curl -L -O https://github.com/lowkeyjojo/Fractured-Time/raw/main/SHA256SUMS.txt
```

To make sure it arrived whole, compare it with `SHA256SUMS.txt`, which lies next to it:
`shasum -a 256 -c SHA256SUMS.txt` (macOS), `sha256sum -c SHA256SUMS.txt` (Linux),
`Get-FileHash fracturedtime-1.0.0.jar` (Windows PowerShell).

## 2. Run Minecraft 26.3 once

Open the Minecraft Launcher, sign in, choose version **26.3**, press Play, and quit at the title screen. This makes the folders that
the next step needs. Then **close the launcher**.

## 3. Install Java 25 (for the installer)

Check first with `java -version`. If it says 25, go on. Otherwise:

- **macOS:** `brew install --cask temurin@25`, or the `.pkg` from [adoptium.net](https://adoptium.net/temurin/releases/?version=25)
  (**aarch64** for an M1 or later, **x64** for an Intel Mac)
- **Windows:** the `.msi` from the same page
- **Linux:** your package manager, or the same page

## 4. Install NeoForge

Download
[neoforge-26.3.0.76-installer.jar](https://maven.neoforged.net/releases/net/neoforged/neoforge/26.3.0.76/neoforge-26.3.0.76-installer.jar)
from NeoForge's own site, then either

- double-click it, leave **Install client** chosen, and press Proceed, or
- run it in a terminal, in the folder it was saved to:

```bash
java -jar neoforge-26.3.0.76-installer.jar --install-client
```

On a Mac, if double-clicking says it "cannot be opened", use the terminal command.

## 5. Put the mod in the `mods` folder

Make the folder if it is not there. Copy `fracturedtime-1.0.0.jar` into it. Do not unzip it.

| System | The folder |
|---|---|
| macOS | `~/Library/Application Support/minecraft/mods` |
| Windows | `%APPDATA%\.minecraft\mods` |
| Linux | `~/.minecraft/mods` |

macOS, in a terminal, from the folder that holds the jar:

```bash
mkdir -p "$HOME/Library/Application Support/minecraft/mods"
cp fracturedtime-1.0.0.jar "$HOME/Library/Application Support/minecraft/mods/"
```

In Finder: Go > Go to Folder, and paste the path. (The Library folder is hidden otherwise.)

Updating later: put the new file in and take the old one out. Two copies in the folder stop the game from starting.

## 6. Give the game enough memory

In the launcher: **Installations** > the NeoForge one > **Edit** > **More Options** > **JVM Arguments**. The launcher gives the game 4 GB
(`-Xmx4G` in that line). Leave everything else in the line as it is, and:

- leave `-Xmx4G` if the computer has 8 GB, or if it is a Mac with 16 GB and you also do step 8 (the game and the model share its memory)
- otherwise change it to `-Xmx6G` if it has 16 GB or more
- if it says `-Xmx2G`, make it `-Xmx4G` at the least

## 7. Play

Choose the **NeoForge** installation next to the Play button and press Play. The first start is slower than usual.

**It worked if** the title screen has a **Mods** button and *Fractured Time* is in the list behind it.

**Make a new world for it.** Do not open a world you care about: the mod changes the worlds it is used in.

The game may ask about **experimental settings** when you make or open the world. That is expected, as the mod adds ages of its own:
choose to go on.

Keys to know (all can be changed in Options > Controls): `M` map, `G` (held) gestures, `J` profile, `Y` look over the thing in your hand, `R` use a power.
On a MacBook, a right-click is a two-finger click on the trackpad; a mouse is a lot easier.

## 8. Let the people really talk (a local AI model)

**Do this step if you want people who are truly alive in conversation**: who understand anything you type, answer in their own words, and
remember it. What they say then comes from an AI model that runs **on your own computer**. It is free, needs no account and no key, and
nothing you say leaves the computer. The mod does not bring the model with it, because of its size.

Without this step the game still runs and the people still live their lives, but they answer only from written lines.

1. Install [Ollama](https://ollama.com/download), the free program that runs the model, and open it. It has to be running while you play.
2. Fetch **one** model, in a terminal:

| Memory in the computer | Command | Download |
|---|---|---|
| 16 GB | `ollama pull qwen3:4b` | 2.5 GB |
| A Mac with 24 GB or more, or a PC whose graphics card has 8 GB or more | `ollama pull gemma4:e4b` | 9.6 GB |
| 8 GB | not advised: the model takes about 5 GB while you play, and the game needs that | |

3. See that it answers, in the same terminal: `ollama run qwen3:4b "Say hello"` (or with the other model's name). Words should come back.
4. Start the game and open your world. The mod finds the model by itself; there is nothing to set.
5. Check it in the game: type `/ftvoices` in the chat. The screen that opens says whether Ollama and a model were found. Press **Say hello**
   there to hear one answer and how many seconds it took. (The same screen can fetch a model too, in place of point 2.)

To talk with someone: right-click them and type, or stand near them and write in Minecraft's own chat (`T`).

## If it runs slowly

A thin laptop has to draw a very sharp screen, so start at the top:

1. Make the window smaller, or choose a lower **Fullscreen Resolution** in Options > Video Settings.
2. Video Settings: Render Distance 8, Simulation Distance 5.
3. Mods > Fractured Time > Config: **Physics** to Minimal, **Waves** to 1, **Particle Density** to 0.5, **Real rain** off.
4. If the computer has 16 GB or less, close Ollama and see whether that helps. The people then use written lines until it runs again.
5. Plug the laptop in; on battery it slows itself down.
6. On a Mac, try the game's other way of drawing: Video Settings > **Graphics API** > *Prefer Vulkan (Experimental)*, then start the game again.
   Minecraft calls it experimental. The mod looks the same with it (seen on a PC, not yet on a Mac). If it is no better, or something looks
   wrong, set it back to *Default*.

The mod's own looks get lighter by themselves when the game runs slowly (Config: **Lighter when slow**).

To have it looked into: go where it is slow, type `/ftreport` in the chat, and play on for half a minute. The numbers are then on the clipboard, and in `fracturedtime-report.txt` in the game's folder. Talk to a villager first, and it says how long the answers took, too. Nothing is sent anywhere by itself.

## If something goes wrong

| What you see | What to do |
|---|---|
| The installer says there is no launcher profile | Do step 2, close the launcher, and try again |
| `java: command not found`, or "Unable to locate a Java Runtime" | Step 3, then open a **new** terminal window |
| No Mods button on the title screen | The plain 26.3 was started: choose the NeoForge installation next to Play |
| Mods button, but no Fractured Time | The jar is in the wrong folder (step 5) |
| "requires minecraft 26.3" or "requires neoforge" | The versions do not match the table at the top |
| It closes by itself, or "out of memory" | Step 6 |
| The people answer only with short set lines | No model is running. Open Ollama, then type `/ftvoices` in the game's chat: it shows what is missing (step 8) |

Still stuck: the newest file in `crash-reports`, or `logs/latest.log`, says why. Both are in the same folder that holds `mods`.
When reporting it, add the computer's model, its memory, and its system version.

## Which systems it has been run on

| System | |
|---|---|
| Windows 11 | Played, tested and filmed on it all through its making |
| macOS, Apple silicon (M1 and later) | Built from source, a few of its tests passed, and the game started, opened a world and drew it rightly, on a rented Mac (27 December 2026). **Not yet played by a person**, and its speed on a real MacBook has not been measured |
| macOS, Intel | Not tried yet. The file is the same |
| Linux | Built from source, and the same tests passed. The drawing could not be tried there (that machine had no screen driver) |

## Taking it out again

Delete the jar from `mods`, and choose the plain 26.3 in the launcher. Worlds made with the mod will not open properly without it.

---

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
