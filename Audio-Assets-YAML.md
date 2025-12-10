# Audio Assets YAML

The `audio_assets.yaml` file defines all audio tracks and the main theme for your ambient system.

---

## File Location

```
game/audio_assets.yaml
```

---

## Basic Structure

```yaml
defaults:
  fade_in: 2.0
  fade_out: 2.0

music:
  track_id_1:
    file: "audio/music_track.ogg"
    type: "mandatory"
    volume: 0.6

ambient:
  track_id_2:
    file: "audio/wind_loop.ogg"
    type: "mandatory"
    volume: 0.5
    # ... more parameters

main_theme:
  file: "audio/theme.mp3"
  duration: 60
  # ... more parameters
```

---

## Sections

### defaults (Optional)

Global default values for tracks:

```yaml
defaults:
  fade_in: 2.0      # Default fade in time
  fade_out: 2.0     # Default fade out time
```

Currently supported defaults:
- `fade_in`
- `fade_out`

### music (Required for music tracks)

Dictionary of music tracks. These play on the **Music** mixer and channels.

```yaml
music:
  bgm_forest:
    file: "music/forest_theme.ogg"
    # ...
```

### ambient (Required for ambient tracks)

Dictionary of ambient tracks. These play on the **Ambient** mixer and channels.

```yaml
ambient:
  wind_loop:
    file: "sfx/wind.ogg"
    # ...
```

*(Note: The old `tracks` key is deprecated but supported for backward compatibility as ambient tracks.)*

### main_theme (Optional)

Main menu theme configuration. See [[Main-Theme]].

---

## Track Parameters

### Required Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `file` | string | Path to audio file |
| `type` | string | `"mandatory"` or `"random"` |

### Optional Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `volume` | float | 1.0 | Base volume (0.0-1.0) |
| `fade_in` | float | 3.0 | Fade in duration (seconds) |
| `fade_out` | float | 3.0 | Fade out duration (seconds) |

### Random Track Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `chance` | float | 0.5 | Elevation probability (0.0-1.0) |
| `interval` | [min, max] | [30, 120] | Elevation duration range |

---

## Track Types

### Mandatory Track
```yaml
ambient:
  ambient_base:
    file: "audio/base_loop.ogg"
    type: "mandatory"
    volume: 0.6
    fade_in: 4.0
    fade_out: 4.0
```

### Random Track
```yaml
ambient:
  bird_calls:
    file: "audio/birds.ogg"
    type: "random"
    volume: 0.5
    chance: 0.4
    interval: [30, 90]
    fade_in: 3.0
    fade_out: 3.0
```

---

## Random Containers

Specify multiple files for variety:

```yaml
ambient:
  footsteps:
    files:                    # Note: 'files' not 'file'
      - "audio/step1.ogg"
      - "audio/step2.ogg"
      - "audio/step3.ogg"
    type: "random"
    volume: 0.4
    chance: 0.3
    interval: [10, 30]
```

Each time the track plays, one file is randomly selected.

See: [[Random-Containers]]

---

## Main Theme Configuration

```yaml
main_theme:
  file: "audio/main_theme.mp3"
  duration: 60
  volume: 0.8
  fade_in: 2.0
  fade_out: 4.0
  after_theme_arrangement: "main_menu"
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `file` | string | Path to theme audio |
| `duration` | float | Playback duration (seconds) |
| `volume` | float | Volume level (0.0-1.0) |
| `fade_in` | float | Fade in duration |
| `fade_out` | float | Fade out duration |
| `after_theme_arrangement` | string | Arrangement to play after theme |

---

## Complete Example

```yaml
# audio_assets.yaml

defaults:
  fade_in: 2.0
  fade_out: 2.0

music:
  forest_bgm:
    file: "music/forest_theme.ogg"
    type: "mandatory"
    volume: 0.5
    fade_in: 5.0
    fade_out: 5.0

  battle_bgm:
    file: "music/battle_theme.ogg"
    type: "mandatory"
    volume: 0.6
    fade_in: 1.0
    fade_out: 2.0

ambient:
  # === MANDATORY TRACKS ===
  
  forest_base:
    file: "audio/forest_ambient.ogg"
    type: "mandatory"
    volume: 0.6
    fade_in: 4.0
    fade_out: 4.0

  city_traffic:
    file: "audio/traffic_loop.ogg"
    type: "mandatory"
    volume: 0.5
    fade_in: 3.0
    fade_out: 3.0

  # === RANDOM TRACKS ===
  
  birds:
    file: "audio/birds.ogg"
    type: "random"
    volume: 0.5
    chance: 0.4
    interval: [30, 90]
    fade_in: 3.0
    fade_out: 3.0

  wind_gust:
    file: "audio/wind_gust.ogg"
    type: "random"
    volume: 0.7
    chance: 0.25
    interval: [20, 60]
    fade_in: 5.0
    fade_out: 4.0

  thunder:
    files:
      - "audio/thunder1.ogg"
      - "audio/thunder2.ogg"
      - "audio/thunder3.ogg"
    type: "random"
    volume: 0.8
    chance: 0.15
    interval: [45, 120]
    fade_in: 1.0
    fade_out: 2.0

# === MAIN THEME ===

main_theme:
  file: "audio/main_theme.mp3"
  duration: 45
  volume: 0.8
  fade_in: 2.0
  fade_out: 4.0
  after_theme_arrangement: "main_menu"
```

---

## Best Practices

### File Paths
- Use forward slashes: `"audio/file.ogg"`
- Paths are relative to `game/` folder
- Keep audio organized in subfolders

### Volume Levels
- Leave headroom for layering (don't max everything at 1.0)
- Base tracks: 0.4-0.7
- Effect tracks: 0.3-0.6
- Accent tracks: 0.5-0.8

### Fade Times
- Base ambient: 3.0-6.0 seconds
- Effects: 1.0-3.0 seconds
- Sudden sounds: 0.5-1.0 seconds

### Track IDs
- Use descriptive, unique names
- Avoid spaces and special characters
- Group related tracks with prefixes: `forest_base`, `forest_birds`

---

## Validation

The system logs errors if configuration is invalid:

```
DynamicAmbientSystem: Error loading configuration: [error details]
```

Common issues:
- Missing `file` or `files` parameter
- Invalid YAML syntax
- File path doesn't exist
- Invalid parameter types
