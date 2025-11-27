# Dynamic Reconfiguration

Arrangements can temporarily override track parameters, allowing the same track to behave differently in different contexts.

---

## Concept

When you define a track in `audio_assets.yaml`, you set its default behavior. Arrangements can override these defaults temporarily. When switching to a different arrangement, tracks revert to their original configuration.

---

## What Can Be Overridden

| Parameter | Description |
|-----------|-------------|
| `volume` | Volume multiplier |
| `type` | Track type (`mandatory` or `random`) |
| `fade_in` | Fade in duration |
| `fade_out` | Fade out duration |
| `play_chance` | Elevation probability (random tracks) |
| `min_duration` | Minimum elevation duration |
| `max_duration` | Maximum elevation duration |

---

## Basic Override

### Default Track Definition

```yaml
# audio_assets.yaml
tracks:
  wind:
    file: "audio/wind.ogg"
    type: "random"
    volume: 0.5
    chance: 0.3
    interval: [30, 90]
    fade_in: 3.0
    fade_out: 3.0
```

### Override in Arrangement

```yaml
# arrangements.yaml
arrangements:
  calm_day:
    tracks:
      wind: { volume: 0.4 }  # Just volume override

  windy_day:
    tracks:
      wind:
        volume: 0.8
        chance: 0.6          # More frequent

  storm:
    tracks:
      wind:
        volume: 1.0
        type: "mandatory"    # Now plays constantly!
        fade_in: 1.0         # Faster fade
```

---

## Type Override

The most powerful override is changing a track's type.

### Random → Mandatory

```yaml
# Default: random wind that occasionally plays
tracks:
  wind:
    type: "random"
    chance: 0.3

# Override: constant wind during storm
arrangements:
  storm:
    tracks:
      wind:
        type: "mandatory"    # Now always plays
        volume: 0.9
```

**Behavior:**
- Track immediately starts playing at target volume
- No longer participates in wave system
- Plays continuously until arrangement changes

### Mandatory → Random

```yaml
# Default: constant background
tracks:
  ambient_hum:
    type: "mandatory"
    volume: 0.5

# Override: occasional in quiet scenes
arrangements:
  quiet_scene:
    tracks:
      ambient_hum:
        type: "random"
        volume: 0.3
        play_chance: 0.2
        min_duration: 20
        max_duration: 60
```

**Behavior:**
- Track fades to minimum volume
- Joins wave system
- Elevates based on chance

---

## Timing Overrides

### Faster Transitions

```yaml
arrangements:
  action_scene:
    tracks:
      effect:
        volume: 0.8
        fade_in: 0.5     # Quick fade in
        fade_out: 0.5    # Quick fade out
```

### Slower Transitions

```yaml
arrangements:
  meditation:
    tracks:
      ambient:
        volume: 0.4
        fade_in: 10.0    # Very slow fade
        fade_out: 10.0
```

---

## Probability Overrides

### Increase Frequency

```yaml
# Default: rare thunder
tracks:
  thunder:
    type: "random"
    chance: 0.1
    interval: [60, 180]

# Override: frequent during storm
arrangements:
  storm:
    tracks:
      thunder:
        chance: 0.5          # Much more likely
        min_duration: 30     # Shorter intervals
        max_duration: 60
```

### Decrease Frequency

```yaml
# Default: frequent birds
tracks:
  birds:
    type: "random"
    chance: 0.5
    interval: [20, 60]

# Override: rare at dusk
arrangements:
  dusk:
    tracks:
      birds:
        chance: 0.15         # Much rarer
        min_duration: 10     # Shorter when they do play
        max_duration: 30
```

---

## Complete Example

### Track Definitions

```yaml
# audio_assets.yaml
tracks:
  forest_base:
    file: "audio/forest_ambient.ogg"
    type: "mandatory"
    volume: 0.6
    fade_in: 4.0
    fade_out: 4.0

  wind:
    file: "audio/wind.ogg"
    type: "random"
    volume: 0.5
    chance: 0.3
    interval: [30, 90]
    fade_in: 3.0
    fade_out: 3.0

  rain:
    file: "audio/rain.ogg"
    type: "random"
    volume: 0.6
    chance: 0.2
    interval: [60, 180]
    fade_in: 5.0
    fade_out: 5.0

  thunder:
    file: "audio/thunder.ogg"
    type: "random"
    volume: 0.7
    chance: 0.1
    interval: [45, 120]
    fade_in: 1.0
    fade_out: 2.0
```

### Arrangement Overrides

```yaml
# arrangements.yaml
arrangements:
  # Calm forest - defaults mostly
  forest_calm:
    tracks:
      forest_base: { volume: 0.6 }
      wind: { volume: 0.4 }

  # Breezy day - more wind
  forest_breezy:
    tracks:
      forest_base: { volume: 0.5 }
      wind:
        volume: 0.7
        chance: 0.5
        min_duration: 45
        max_duration: 120

  # Light rain
  forest_rain:
    tracks:
      forest_base: { volume: 0.4 }
      wind: { volume: 0.5 }
      rain:
        type: "mandatory"      # Constant rain
        volume: 0.6
        fade_in: 8.0           # Slow rain start

  # Storm - everything intense
  forest_storm:
    tracks:
      forest_base: { volume: 0.3 }
      wind:
        type: "mandatory"      # Constant wind
        volume: 0.9
        fade_in: 2.0
      rain:
        type: "mandatory"
        volume: 0.8
      thunder:
        chance: 0.4            # Frequent thunder
        volume: 0.9
        min_duration: 20
        max_duration: 45
```

### Usage

```renpy
label forest_weather_demo:
    scene bg forest
    
    ambient play "forest_calm"
    "A peaceful day in the forest."
    
    ambient play "forest_breezy" fade 5.0
    "The wind picks up..."
    
    ambient play "forest_rain" fade 8.0
    "Rain begins to fall."
    
    ambient play "forest_storm" fade 3.0
    "A storm erupts!"
    
    # Return to calm
    ambient play "forest_calm" fade 10.0
    "The storm passes, peace returns."
```

---

## Reversion Behavior

When switching arrangements, tracks revert to their defaults:

```
forest_storm (wind: mandatory, volume 0.9)
    ↓
forest_calm (wind: random, volume 0.4)
```

The system:
1. Reads original track config from `audio_assets.yaml`
2. Applies new arrangement overrides (or defaults)
3. Fades to new target volumes
4. Changes type behavior accordingly

---

## Best Practices

### Design for Flexibility
Define tracks with sensible defaults that work in most cases, then override for special situations.

### Document Overrides
Comment your arrangements to explain why overrides exist:

```yaml
arrangements:
  storm:
    tracks:
      # Wind becomes constant during storm
      wind:
        type: "mandatory"
        volume: 0.9
```

### Test Transitions
Verify that switching between arrangements with different overrides sounds natural.

### Avoid Extreme Changes
Gradual changes sound more natural than dramatic jumps:

```yaml
# Good: gradual progression
calm:    { wind: { volume: 0.3 } }
breezy:  { wind: { volume: 0.5 } }
windy:   { wind: { volume: 0.7 } }
storm:   { wind: { volume: 0.9, type: "mandatory" } }

# Jarring: sudden jump
calm:    { wind: { volume: 0.2 } }
storm:   { wind: { volume: 1.0, type: "mandatory" } }
```
