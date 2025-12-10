# CDS Reference

Creator-Defined Statements (CDS) provide native Ren'Py commands for controlling the ambient system.

---

## Requirements

- **Ren'Py Version:** 8.5.0 or higher
- **File:** `game/libs/rpda/02-rpda-cds.rpy`

---

## Installation

Copy the CDS file to your project:

```
game/
└── libs/
    └── rpda/
        └── 02-rpda-cds.rpy
```

The `02-` prefix ensures it loads early during initialization.

---

## Command Reference

### ambient play

Play an arrangement.

```renpy
ambient play "arrangement_name"
ambient play "arrangement_name" fade <seconds>
```

**Parameters:**
- `arrangement_name` — Name of arrangement from `arrangements.yaml`
- `fade` — Optional fade time override

**Examples:**
```renpy
ambient play "forest_morning"
ambient play "forest_night" fade 5.0
```

**Equivalent Python:**
```renpy
$ ambient.play_arrangement("forest_morning")
$ ambient.play_arrangement("forest_night", fade_time=5.0)
```

---

### ambient stop

Stop the ambient system or a specific category.

```renpy
ambient stop
ambient stop fade <seconds>
ambient stop <category>
ambient stop <category> fade <seconds>
```

**Parameters:**
- `category` — Optional: `"music"` or `"ambient"`. If omitted, stops everything.
- `fade` — Optional fade time override.

**Examples:**
```renpy
ambient stop                    # Stop everything
ambient stop fade 3.0           # Stop everything with 3s fade
ambient stop music              # Stop only music
ambient stop ambient fade 2.0   # Stop only ambient sounds
```

**Equivalent Python:**
```renpy
$ ambient.stop_ambient(fade_out=True)
$ ambient.stop_category("music")
$ ambient.stop_category("ambient", fade_out=True)
```

---

### ambient layer

Control arrangement layers.

```renpy
ambient layer "layer_name" on
ambient layer "layer_name" off
ambient layer "layer_name" on fade <seconds>
ambient layer "layer_name" off fade <seconds>
```

**Parameters:**
- `layer_name` — Name of layer from current arrangement
- `on` / `off` — Enable or disable the layer
- `fade` — Optional fade time

**Examples:**
```renpy
ambient layer "rain" on
ambient layer "rain" off fade 2.0
ambient layer "storm" on fade 3.0
```

**Equivalent Python:**
```renpy
$ ambient.set_layer("rain", True)
$ ambient.set_layer("rain", False, fade_time=2.0)
```

---

### ambient volume

Set the master volume or category volume.

```renpy
ambient volume <float>
ambient volume <category> <float>
```

**Parameters:**
- `category` — Optional: `"music"` or `"ambient"`.
- `float` — Volume level (0.0 to 1.0)

**Examples:**
```renpy
ambient volume 0.5          # Set global multiplier
ambient volume music 0.8    # Set music base volume
ambient volume ambient 1.0  # Set ambient base volume
```

**Equivalent Python:**
```renpy
$ ambient.set_base_volume(0.5)           # Sets both
$ ambient.set_base_volume(0.8, "music")  # Sets music only
$ ambient.set_base_volume(1.0, "ambient") # Sets ambient only
```

---

### ambient pause

Pause all ambient playback.

```renpy
ambient pause
```

**Equivalent Python:**
```renpy
$ ambient.pause_ambient()
```

---

### ambient resume

Resume paused ambient playback.

```renpy
ambient resume
```

**Equivalent Python:**
```renpy
$ ambient.resume_ambient()
```

---

### ambient start_theme

Start the main theme sequence (theme → ambient).

```renpy
ambient start_theme
```

**Equivalent Python:**
```renpy
$ ambient.start_with_main_theme()
```

---

### ambient schedule

Schedule an arrangement to play after a delay.

```renpy
ambient schedule "arrangement_name" in <seconds>
```

**Parameters:**
- `arrangement_name` — Target arrangement
- `in` — Keyword (required)
- `seconds` — Delay in seconds

**Examples:**
```renpy
ambient schedule "storm" in 30.0
ambient schedule "night_ambient" in 60.0
```

**Equivalent Python:**
```renpy
$ ambient.schedule_arrangement("storm", 30.0)
```

---

### ambient debug

Debug commands for development.

```renpy
ambient debug info
ambient debug runtime
ambient debug tracks
ambient debug ui
```

**Subcommands:**

| Command | Description |
|---------|-------------|
| `info` | Show basic system state (notification + console) |
| `runtime` | Show ambient runtime duration |
| `tracks` | Print all track states to console |
| `ui` | Toggle debug overlay screen |

**Examples:**
```renpy
ambient debug info      # "Ambient Active: True"
ambient debug tracks    # Prints track details to console
ambient debug ui        # Shows/hides debug overlay
```

---

## Complete Example

```renpy
label forest_adventure:
    scene bg forest_day
    
    # Start forest ambient
    ambient play "forest_day"
    
    "You enter the peaceful forest."
    "Birds sing in the trees above."
    
    menu:
        "Wait for rain":
            jump rain_scene
        "Continue walking":
            jump walking_scene

label rain_scene:
    "Dark clouds gather overhead..."
    
    # Add rain layer
    ambient layer "rain" on fade 3.0
    
    "It begins to rain."
    
    "The rain intensifies..."
    
    # Add storm layer
    ambient layer "storm" on fade 2.0
    
    "Thunder rumbles in the distance!"
    
    # Lower volume during dialogue
    ambient volume 0.4
    
    "You seek shelter under a large tree."
    
    # Restore volume
    ambient volume 0.7
    
    # Schedule transition to night
    ambient schedule "forest_night" in 10.0
    
    "You wait out the storm..."
    
    pause 10.0
    
    "Night falls as the storm passes."
    
    return

label walking_scene:
    "You continue deeper into the forest."
    
    # Pause ambient for dramatic moment
    ambient pause
    
    "Suddenly, you hear something..."
    
    pause 2.0
    
    # Resume ambient
    ambient resume
    
    "It was just the wind."
    
    # Stop ambient when leaving
    ambient stop fade 3.0
    
    return
```

---

## Syntax Notes

### String Quotes
Arrangement and layer names must be quoted:
```renpy
ambient play "forest"      # Correct
ambient play forest        # Error
```

### Fade Keyword
The `fade` keyword is optional but must precede the time value:
```renpy
ambient play "scene" fade 3.0    # Correct
ambient play "scene" 3.0         # Error
```

### Case Sensitivity
Commands are case-sensitive:
```renpy
ambient play "Forest"    # Looks for "Forest"
ambient play "forest"    # Looks for "forest"
```

---

## Error Handling

### Arrangement Not Found
```
Arrangement 'invalid_name' not found.
```
Check that the arrangement exists in `arrangements.yaml`.

### Layer Not Found
```
Layer 'invalid_layer' not found in arrangement 'scene'.
```
Check that the layer is defined in the current arrangement.

### System Not Initialized
If `ambient` object doesn't exist, commands silently fail. Ensure `dynamic_ambient.rpy` is loaded.

---

## CDS vs Python API

| Task | CDS | Python API |
|------|-----|------------|
| Play arrangement | `ambient play "name"` | `$ ambient.play_arrangement("name")` |
| Stop | `ambient stop` | `$ ambient.stop_ambient()` |
| Layer on | `ambient layer "x" on` | `$ ambient.set_layer("x", True)` |
| Volume | `ambient volume 0.5` | `$ ambient.set_base_volume(0.5)` |
| Complex logic | ❌ Use Python | ✅ Full control |

**When to use CDS:**
- Simple, linear scripts
- Quick prototyping
- Cleaner script readability

**When to use Python API:**
- Complex conditional logic
- Dynamic arrangement names
- Integration with game systems
