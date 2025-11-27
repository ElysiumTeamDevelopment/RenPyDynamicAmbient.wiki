# Arrangements

Arrangements are predefined audio scenes that specify which tracks play and at what volumes.

---

## Concept

An arrangement defines:
- Which tracks are active
- Volume multipliers for each track
- Optional layers that can be toggled
- Optional auto-transitions to other arrangements

Think of arrangements as "presets" for your ambient soundscape.

---

## Basic Structure

```yaml
# arrangements.yaml
arrangements:
  arrangement_name:
    tracks:
      track_id: { volume: 0.8 }
      another_track: { volume: 0.5 }
```

### Example
```yaml
arrangements:
  forest_morning:
    tracks:
      forest_base: { volume: 0.6 }
      birds: { volume: 0.8 }
      morning_insects: { volume: 0.3 }
```

---

## Playing Arrangements

### Using CDS
```renpy
ambient play "forest_morning"
ambient play "forest_morning" fade 3.0
```

### Using Python API
```renpy
$ ambient.play_arrangement("forest_morning")
$ ambient.play_arrangement("forest_morning", fade_time=3.0)
```

---

## Strict Isolation

When you switch arrangements, the system enforces **strict isolation**:

- Tracks in the new arrangement start playing
- Tracks NOT in the new arrangement automatically stop
- No "leaking" of sounds between scenes

```renpy
# Playing forest (has: forest_base, birds, wind)
ambient play "forest"

# Switch to cave (has: cave_drips, echo)
ambient play "cave"
# forest_base, birds, wind automatically fade out
# Only cave_drips and echo play
```

---

## Layers

Layers are optional track groups within an arrangement that can be toggled on/off.

### Definition
```yaml
arrangements:
  outdoor_scene:
    tracks:
      nature_base: { volume: 0.5 }
      birds: { volume: 0.4 }
    
    layers:
      rain:
        rain_sound: { volume: 0.7 }
        thunder: { volume: 0.4 }
      
      wind:
        strong_wind: { volume: 0.6 }
```

### Usage
```renpy
# Start base arrangement
ambient play "outdoor_scene"

# Enable rain layer
ambient layer "rain" on

# Disable rain layer with fade
ambient layer "rain" off fade 2.0

# Enable wind layer
ambient layer "wind" on fade 3.0
```

### Layer Behavior
- Layers inherit from the base arrangement
- Multiple layers can be active simultaneously
- Layer tracks merge with base tracks
- If same track in base and layer, layer volume wins

See: [[Layers]]

---

## Auto-Transitions

Arrangements can automatically transition to another arrangement after a duration.

### Configuration
```yaml
arrangements:
  intro_music:
    duration: 30.0              # Play for 30 seconds
    auto_next: "main_ambient"   # Then switch to this
    tracks:
      intro_track: { volume: 0.8 }

  main_ambient:
    tracks:
      ambient_base: { volume: 0.6 }
```

### Use Cases
- Intro → Loop patterns
- Time-of-day progressions
- Tension building sequences

### Example: Day Cycle
```yaml
arrangements:
  morning:
    duration: 300.0           # 5 minutes
    auto_next: "midday"
    tracks:
      morning_birds: { volume: 0.6 }

  midday:
    duration: 300.0
    auto_next: "evening"
    tracks:
      cicadas: { volume: 0.5 }

  evening:
    duration: 300.0
    auto_next: "night"
    tracks:
      crickets: { volume: 0.4 }

  night:
    # No auto_next - stays here
    tracks:
      night_ambient: { volume: 0.3 }
```

---

## Volume Multipliers

The `volume` in arrangements is a **multiplier** applied to the track's base volume.

```
final_volume = track_base_volume × base_volume × arrangement_multiplier
```

### Example
```yaml
# audio_assets.yaml
tracks:
  wind:
    file: "audio/wind.ogg"
    volume: 0.8              # Base volume

# arrangements.yaml
arrangements:
  calm:
    tracks:
      wind: { volume: 0.5 }  # 0.8 × 0.5 = 0.4 effective

  stormy:
    tracks:
      wind: { volume: 1.2 }  # 0.8 × 1.2 = 0.96 effective
```

---

## Dynamic Reconfiguration

Arrangements can override track parameters temporarily:

```yaml
arrangements:
  storm_override:
    tracks:
      wind:
        volume: 0.9
        type: "mandatory"     # Was "random", now constant
        fade_in: 1.0          # Faster fade
```

When switching away, tracks revert to their defaults from `audio_assets.yaml`.

See: [[Dynamic-Reconfiguration]]

---

## Complete Example

```yaml
# arrangements.yaml
arrangements:
  # Intro that transitions to loop
  forest_intro:
    duration: 10.0
    auto_next: "forest_loop"
    tracks:
      forest_base: { volume: 0.3 }  # Quiet intro

  # Main loop
  forest_loop:
    tracks:
      forest_base: { volume: 0.6 }
      birds: { volume: 0.5 }
      wind: { volume: 0.4 }
    
    layers:
      rain:
        rain_light: { volume: 0.6 }
        rain_drops: { volume: 0.4 }
      
      storm:
        thunder: { volume: 0.8 }
        heavy_rain: { volume: 0.9 }
        wind:
          volume: 1.0
          type: "mandatory"

  # Night variant
  forest_night:
    tracks:
      forest_base: { volume: 0.4 }
      crickets: { volume: 0.5 }
      owl: { volume: 0.3 }
    # No birds - they're sleeping
```

### Usage in Script
```renpy
label forest_scene:
    # Start with intro, auto-transitions to loop
    ambient play "forest_intro"
    
    "You enter the forest..."
    
    # Later, it starts raining
    ambient layer "rain" on fade 5.0
    "Rain begins to fall."
    
    # Storm intensifies
    ambient layer "storm" on fade 3.0
    "Thunder rumbles overhead!"
    
    # Night falls
    ambient play "forest_night" fade 10.0
    "As night falls, the forest changes..."
```
