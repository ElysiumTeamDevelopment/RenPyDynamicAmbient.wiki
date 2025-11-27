# Quick Start

Get the Dynamic Ambient System running in 5 minutes.

---

## Minimal Setup

### 1. Create audio_assets.yaml

```yaml
# game/audio_assets.yaml
tracks:
  background:
    file: "audio/ambient.ogg"
    type: "mandatory"
    volume: 0.6
```

### 2. Create arrangements.yaml

```yaml
# game/arrangements.yaml
arrangements:
  default:
    tracks:
      background: { volume: 0.6 }
```

### 3. Play in Your Script

**Using CDS (Ren'Py 8.5.0+):**
```renpy
label start:
    ambient play "default"
    "Ambient is now playing..."
```

**Using Python API:**
```renpy
label start:
    $ ambient.play_arrangement("default")
    "Ambient is now playing..."
```

---

## Complete Example

### File Structure
```
game/
├── audio/
│   ├── forest_base.ogg
│   ├── birds.ogg
│   ├── wind.ogg
│   └── main_theme.mp3
├── audio_assets.yaml
├── arrangements.yaml
└── script.rpy
```

### audio_assets.yaml
```yaml
defaults:
  fade_in: 2.0
  fade_out: 2.0

tracks:
  forest_base:
    file: "audio/forest_base.ogg"
    type: "mandatory"
    volume: 0.6
    fade_in: 4.0
    fade_out: 4.0

  birds:
    file: "audio/birds.ogg"
    type: "random"
    volume: 0.5
    chance: 0.4
    interval: [30, 90]
    fade_in: 3.0
    fade_out: 3.0

  wind:
    file: "audio/wind.ogg"
    type: "random"
    volume: 0.7
    chance: 0.3
    interval: [45, 120]
    fade_in: 5.0
    fade_out: 4.0

main_theme:
  file: "audio/main_theme.mp3"
  duration: 45
  volume: 0.8
  fade_in: 2.0
  fade_out: 3.0
  after_theme_arrangement: "forest_day"
```

### arrangements.yaml
```yaml
arrangements:
  forest_day:
    tracks:
      forest_base: { volume: 0.6 }
      birds: { volume: 0.5 }
      wind: { volume: 0.4 }

  forest_night:
    tracks:
      forest_base: { volume: 0.4 }
      wind: { volume: 0.6 }
    # Birds don't play at night - strict isolation
```

### script.rpy
```renpy
label start:
    scene bg forest_day
    
    # Start with main theme, then transition to forest_day
    $ ambient.start_with_main_theme()
    
    "You find yourself in a peaceful forest..."
    
    "The birds sing softly in the trees."
    
    menu:
        "Wait until nightfall":
            jump forest_night_scene
        "Continue exploring":
            jump explore

label forest_night_scene:
    scene bg forest_night
    
    # Switch to night arrangement - birds automatically stop
    ambient play "forest_night" fade 3.0
    
    "Night falls over the forest..."
    "The wind picks up as the birds go silent."
    
    return

label explore:
    "You continue deeper into the forest..."
    return
```

---

## Main Menu Auto-Start

To automatically start ambient in the main menu, include `ambient_auto_start.rpy`:

```renpy
# ambient_auto_start.rpy is already configured to:
# 1. Start main theme when main menu shows
# 2. Transition to after_theme_arrangement
# 3. Stop ambient when leaving main menu
```

The system reads `after_theme_arrangement` from your `main_theme` config in `audio_assets.yaml`.

---

## Common Patterns

### Location-Based Ambient
```renpy
label city_street:
    scene bg city
    ambient play "city_ambient"
    "The city bustles around you..."

label quiet_room:
    scene bg room
    ambient play "indoor_quiet"
    "Peace and quiet at last."
```

### Layered Effects
```yaml
# arrangements.yaml
arrangements:
  outdoor_base:
    tracks:
      nature_base: { volume: 0.5 }
    layers:
      rain:
        rain_sound: { volume: 0.7 }
        thunder: { volume: 0.4 }
```

```renpy
label outdoor_scene:
    ambient play "outdoor_base"
    "A calm day outside."
    
    "Suddenly, clouds gather..."
    ambient layer "rain" on fade 2.0
    
    "It starts to rain."
```

### Scheduled Transitions
```renpy
label dawn_scene:
    ambient play "night_ambient"
    "You wait for sunrise..."
    
    # Schedule transition in 30 seconds
    ambient schedule "morning_ambient" in 30.0
    
    pause 30.0
    "The sun rises."
```

---

## Next Steps

- [[Track-Types]] — Understand mandatory vs random tracks
- [[Arrangements]] — Create complex audio scenes
- [[CDS-Reference]] — Full CDS command reference
- [[Python-API]] — Complete API documentation
