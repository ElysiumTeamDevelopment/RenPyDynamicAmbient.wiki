# Demo Project

A complete working demo project is included to help you understand how the Dynamic Ambient System works in practice.

---

## Download

### Option A: Download Release

1. Go to [Releases](https://github.com/ElysiumTeamDevelopment/RenPyDynamicAmbient/releases)
2. Download the latest release archive
3. Extract the archive
4. Demo project is in `example/RPDA_Demo_Project/`

### Option B: Clone Repository

```bash
git clone https://github.com/ElysiumTeamDevelopment/RenPyDynamicAmbient.git
```

Demo project location:
```
RenPyDynamicAmbient/
└── example/
    └── RPDA_Demo_Project/
```

---

## Running the Demo

### Step 1: Download Ren'Py SDK

Download Ren'Py SDK 8.4+ from [renpy.org](https://www.renpy.org/latest.html).

### Step 2: Open the Project

1. Launch Ren'Py SDK
2. Click "preferences" and add the path to `example/` folder
3. Or copy `RPDA_Demo_Project` folder to your Ren'Py projects directory
4. Select "RPDA_Demo_Project" from the project list
5. Click "Launch Project"

### Step 3: Explore

The demo will:
1. Show main menu with ambient playing
2. Run arrangement tests
3. Run CDS command tests

---

## Demo Structure

```
RPDA_Demo_Project/
└── game/
    ├── audio/                    # Sample audio files
    │   ├── 1.ogg                 # Mandatory track 1
    │   ├── 2.ogg                 # Mandatory track 2
    │   ├── 3.ogg                 # Random wind
    │   ├── 4.ogg                 # Random nature
    │   ├── 5.ogg                 # Random atmosphere
    │   └── main_menu.mp3         # Main theme
    │
    ├── libs/rpda/
    │   └── 02-rpda-cds.rpy       # CDS implementation
    │
    ├── python-packages/yaml/     # PyYAML library
    │
    ├── dynamic_ambient.rpy       # Core system (compiled)
    ├── ambient_auto_start.rpy    # Main menu auto-start
    ├── ambient_integration.rpy   # Settings UI
    ├── debug_ambient.rpy         # Debug overlay
    │
    ├── audio_assets.yaml         # Track configuration
    ├── arrangements.yaml         # Arrangement configuration
    │
    ├── script.rpy                # Main game script
    ├── test_arrangement.rpy      # Arrangement tests
    └── test_cds.rpy              # CDS command tests
```

---

## Configuration Files

### audio_assets.yaml

```yaml
defaults:
  fade_in: 2.0
  fade_out: 2.0

tracks:
  # Mandatory background tracks
  "1":
    file: "audio/1.ogg"
    type: "mandatory"
    volume: 0.6
    fade_in: 4.0
    fade_out: 4.0

  "2":
    file: "audio/2.ogg"
    type: "mandatory"
    volume: 0.4
    fade_in: 5.0
    fade_out: 3.0

  # Random atmospheric tracks
  random_wind:
    file: "audio/3.ogg"
    type: "random"
    volume: 0.8
    chance: 0.3
    interval: [45, 180]
    fade_in: 6.0
    fade_out: 4.0

  random_nature:
    file: "audio/4.ogg"
    type: "random"
    volume: 0.5
    chance: 0.4
    interval: [30, 120]

  random_atmosphere:
    file: "audio/5.ogg"
    type: "random"
    volume: 0.7
    chance: 0.25
    interval: [60, 240]

main_theme:
  file: "main_menu.mp3"
  duration: 40
  volume: 0.8
  fade_in: 2.0
  fade_out: 4.0
  after_theme_arrangement: "main_menu_test"
```

### arrangements.yaml

```yaml
arrangements:
  # Intro -> Loop Example
  calm_morning_intro:
    duration: 10.0
    auto_next: "calm_morning_loop"
    tracks:
      "1": { volume: 0.3 }
      random_nature: { volume: 0.4 }

  calm_morning_loop:
    tracks:
      "1": { volume: 0.5 }
      "2": { volume: 0.6 }

  # Main Menu Arrangement
  main_menu_test:
    tracks:
      "1": { volume: 0.6 }
      "2": { volume: 0.4 }
      random_wind: { volume: 0.8 }
      random_nature: { volume: 0.5 }
      random_atmosphere: { volume: 0.7 }

  # Layers Example
  tense_evening:
    tracks:
      "2": { volume: 0.6 }
      random_nature: { volume: 0.8 }
    layers:
      rain_layer:
        tracks:
          random_atmosphere: { volume: 0.9 }

  # Dynamic Reconfiguration Example
  storm_override:
    tracks:
      "2": { volume: 0.5 }
      random_wind:
        volume: 0.9
        type: "mandatory"
        fade_in: 2.0
```

---

## Test Scripts

### test_arrangement.rpy

Tests the arrangement system:
- **Intro → Loop** — Auto-transition after 10 seconds
- **Layers** — Enable/disable rain layer
- **Dynamic Reconfiguration** — Change track type at runtime

```renpy
label test_intro_loop:
    $ ambient.play_arrangement("calm_morning_intro")
    # Auto-switches to calm_morning_loop after 10s

label test_layers:
    $ ambient.play_arrangement("tense_evening")
    $ ambient.set_layer("rain_layer", True)
    # ...
    $ ambient.set_layer("rain_layer", False, fade_time=1.0)

label test_reconfig:
    $ ambient.play_arrangement("storm_override")
    # random_wind becomes mandatory
```

### test_cds.rpy

Tests all CDS commands:

```renpy
label test_cds:
    # 1. Start theme
    ambient start_theme
    
    # 2. Play arrangement
    ambient play "calm_morning" fade 2.0
    
    # 3. Debug commands
    ambient debug info
    ambient debug tracks
    
    # 4. Layer control
    ambient layer "rain" on fade 1.0
    
    # 5. Volume control
    ambient volume 0.5
    
    # 6. Scheduling
    ambient schedule "storm_override" in 3.0
    
    # 7. Pause/Resume
    ambient pause
    ambient resume
    
    # 8. Stop
    ambient stop fade 2.0
```

---

## What to Observe

### Main Menu
- Main theme plays for 40 seconds
- Fades out and transitions to `main_menu_test` arrangement
- Random tracks occasionally elevate (wave system)

### Arrangement Tests
- Volume changes when switching arrangements
- Auto-transition from intro to loop
- Layer activation/deactivation

### CDS Tests
- Each command executes with visual/audio feedback
- Check console for debug output

### Debug UI
Press or call `ambient debug ui` to see:
- Active tracks and volumes
- Current arrangement
- Wave system state
- Timer counts

---

## Using Demo as Template

You can use the demo project as a starting point:

1. Copy `RPDA_Demo_Project` to your Ren'Py projects folder
2. Rename the project folder
3. Replace audio files in `game/audio/`
4. Edit `audio_assets.yaml` with your tracks
5. Edit `arrangements.yaml` with your scenes
6. Modify `script.rpy` for your game

---

## Troubleshooting Demo

### No sound
- Check Ren'Py volume settings
- Verify audio files exist in `game/audio/`
- Check console for errors

### CDS commands not working
- Ensure `libs/rpda/02-rpda-cds.rpy` exists
- Requires Ren'Py 8.5.0+

### "Module yaml not found"
- PyYAML should be pre-installed in `python-packages/`
- If missing, install: `pip install pyyaml -t game/python-packages`
