# Quick Start

This guide will get you from zero to working ambient audio in your Ren'Py project.

---

## Prerequisites

Before starting, you need:
- **Ren'Py SDK** installed ([download here](https://www.renpy.org/latest.html))
- **A Ren'Py project** (new or existing)
- **Audio files** for your ambient (OGG format recommended)

---

## Step 1: Download RPDA

### Option A: Download from Releases (Recommended)
1. Go to [Releases](https://github.com/ElysiumTeamDevelopment/RenPyDynamicAmbient/releases)
2. Download the latest `.zip` archive
3. Extract it anywhere on your computer

### Option B: Clone with Git
```bash
git clone https://github.com/ElysiumTeamDevelopment/RenPyDynamicAmbient.git
```

After download, you'll have a folder with these files:
```
RenPyDynamicAmbient/
├── dynamic_ambient.rpy      ← Main system file
├── ambient_auto_start.rpy   ← Auto-start in main menu
├── ambient_integration.rpy  ← Settings UI
├── audio_assets.yaml        ← Track configuration
├── arrangements.yaml        ← Scene presets
└── libs/rpda/
    └── 02-rpda-cds.rpy      ← CDS commands
```

---

## Step 2: Install PyYAML

The system needs PyYAML library to read configuration files.

### Windows (Command Prompt or PowerShell)
```bash
pip install pyyaml -t "C:\path\to\your\game\python-packages"
```

### macOS / Linux
```bash
pip install pyyaml -t /path/to/your/game/python-packages
```

**Replace the path** with your actual project's `game` folder path.

**Example:** If your project is at `C:\RenPy\MyGame`, the command is:
```bash
pip install pyyaml -t "C:\RenPy\MyGame\game\python-packages"
```

After installation, you should see a `yaml` folder inside `game/python-packages/`.

---

## Step 3: Copy Files to Your Project

Copy these files from the downloaded RPDA folder to your project's `game/` folder:

| Copy this file | To your project's |
|----------------|-------------------|
| `dynamic_ambient.rpy` | `game/dynamic_ambient.rpy` |
| `audio_assets.yaml` | `game/audio_assets.yaml` |
| `arrangements.yaml` | `game/arrangements.yaml` |

### Optional files (copy if you want these features):

| File | What it does |
|------|--------------|
| `ambient_auto_start.rpy` | Automatically plays ambient in main menu |
| `ambient_integration.rpy` | Adds "Ambient Settings" to preferences screen |
| `libs/rpda/02-rpda-cds.rpy` | Enables `ambient play` commands (needs Ren'Py 8.5.0+) |

For CDS support, create the folder structure:
```
game/
└── libs/
    └── rpda/
        └── 02-rpda-cds.rpy
```

---

## Step 4: Add Your Audio Files

Put your audio files in `game/audio/` folder:

```
game/
└── audio/
    ├── forest_base.ogg      ← Your ambient loop
    ├── birds.ogg            ← Random bird sounds
    └── wind.ogg             ← Random wind sounds
```

**Audio format tips:**
- Any format supported by Ren'Py works (OGG, MP3, WAV, FLAC, OPUS)
- OGG recommended for smaller file size
- Ambient loops should be **seamless** (no click at loop point)

---

## Step 5: Configure Your Tracks

Open `game/audio_assets.yaml` and replace the content with your tracks:

```yaml
# game/audio_assets.yaml

defaults:
  fade_in: 2.0
  fade_out: 2.0

music:
  forest_bgm:
    file: "audio/forest_bgm.ogg"
    type: "mandatory"
    volume: 0.5

ambient:
  # This track plays continuously (mandatory)
  forest_base:
    file: "audio/forest_base.ogg"
    type: "mandatory"
    volume: 0.6

  # This track plays randomly (random)
  birds:
    file: "audio/birds.ogg"
    type: "random"
    volume: 0.5
    chance: 0.4              # 40% chance to play
    interval: [30, 90]       # plays for 30-90 seconds

  # Another random track
  wind:
    file: "audio/wind.ogg"
    type: "random"
    volume: 0.5
    chance: 0.3
    interval: [20, 60]
```

**What does this mean?**
- `type: "mandatory"` — plays all the time (your base ambient loop)
- `type: "random"` — plays occasionally (birds chirping, wind gusts, etc.)
- `chance: 0.4` — 40% probability to start playing when the system decides
- `interval: [30, 90]` — when it plays, it plays for 30 to 90 seconds

---

## Step 6: Create an Arrangement

Open `game/arrangements.yaml` and define your audio scene:

```yaml
# game/arrangements.yaml

arrangements:
  forest:
    tracks:
      forest_bgm: { volume: 0.5 }
      forest_base: { volume: 0.6 }
      birds: { volume: 0.5 }
      wind: { volume: 0.4 }
```

An **arrangement** is a preset that says "play these tracks together". You can have many arrangements for different locations (forest, city, cave, etc.).

---

## Step 7: Play It in Your Script

Open `game/script.rpy` and add:

### If you have CDS installed (Ren'Py 8.5.0+):
```renpy
label start:
    scene bg forest
    
    ambient play "forest"
    
    "You enter the forest. Listen to the ambient sounds..."
    
    "Birds chirp occasionally in the trees."
    
    ambient stop
    
    return
```

### If you don't have CDS (or Ren'Py < 8.5.0):
```renpy
label start:
    scene bg forest
    
    $ ambient.play_arrangement("forest")
    
    "You enter the forest. Listen to the ambient sounds..."
    
    "Birds chirp occasionally in the trees."
    
    $ ambient.stop_ambient()
    
    return
```

---

## Step 8: Launch and Test

1. Open Ren'Py SDK
2. Select your project
3. Click **"Launch Project"**
4. You should hear your ambient playing!

### Check the console for:
```
DynamicAmbientSystem: Registering X ambient channels.
DynamicAmbientSystem: Configuration loaded successfully.
```

If you see errors, check [[Troubleshooting]].

---

## What's Next?

Now that you have basic ambient working:

- **Add more tracks** — Edit `audio_assets.yaml`
- **Create more arrangements** — Edit `arrangements.yaml` for different locations
- **Add layers** — Dynamic effects like rain, see [[Layers]]
- **Use auto-transitions** — Intro → Loop patterns, see [[Arrangements]]
- **Debug issues** — Use `ambient debug ui` command, see [[Debugging]]

---

## Quick Reference

### Track Types
| Type | Behavior |
|------|----------|
| `mandatory` | Always playing |
| `random` | Plays occasionally based on `chance` |

### Common Commands
```renpy
ambient play "arrangement_name"     # Start playing
ambient stop                        # Stop all
ambient layer "rain" on             # Enable layer
ambient volume 0.5                  # Set volume to 50%
ambient debug ui                    # Show debug overlay
```

### File Locations
```
game/
├── audio/                    ← Your audio files
├── audio_assets.yaml         ← Track definitions
├── arrangements.yaml         ← Scene presets
├── dynamic_ambient.rpy       ← System (don't edit)
└── python-packages/yaml/     ← PyYAML library
```
