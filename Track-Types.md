# Track Types

The Dynamic Ambient System supports two fundamental track types: **Mandatory** and **Random**.

---

## Mandatory Tracks

Mandatory tracks play continuously from the moment the system starts until it stops.

### Characteristics
- Start immediately when arrangement plays
- Loop continuously
- Always audible (subject to volume settings)
- Ideal for base ambient layers

### Configuration
```yaml
tracks:
  forest_base:
    file: "audio/forest_ambient.ogg"
    type: "mandatory"
    volume: 0.6
    fade_in: 4.0
    fade_out: 4.0
```

### Use Cases
- Background atmosphere (wind, room tone, traffic)
- Continuous environmental sounds
- Base layer that other sounds play over

### Behavior
```
System Start → Fade In → Play Loop → ... → System Stop → Fade Out
```

---

## Random Tracks

Random tracks play intermittently based on probability and the wave system.

### Characteristics
- Play at minimum volume initially
- Elevated to audible volume by wave system
- Duration controlled by `interval` parameter
- Add variety and dynamics to soundscape

### Configuration
```yaml
tracks:
  bird_calls:
    file: "audio/birds.ogg"
    type: "random"
    volume: 0.5
    chance: 0.4           # 40% chance per wave
    interval: [30, 120]   # Play 30-120 seconds when elevated
    fade_in: 3.0
    fade_out: 3.0
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `chance` | float | Probability (0.0-1.0) of elevation per attempt |
| `interval` | [min, max] | Duration range in seconds when elevated |

### Behavior
```
Start at minimum_volume → Wave triggers → Chance roll succeeds →
Fade to target volume → Play for interval duration → Fade back to minimum
```

---

## Wave System

The wave system controls when and how random tracks become audible.

### How It Works

1. **Initial Cooldown** — System waits ~15 seconds after start
2. **Wave Start** — System determines wave size (1-3 tracks)
3. **Elevation Attempts** — Each random track rolls against its `chance`
4. **Elevation** — Successful tracks fade to target volume
5. **Duration** — Tracks play for random time within `interval`
6. **Lowering** — Tracks fade back to minimum volume
7. **Rest Period** — 10-30 second cooldown before next wave
8. **Repeat**

### Wave Parameters (System Defaults)
```python
minimum_rest_time = 10.0      # Min seconds between waves
maximum_rest_time = 30.0      # Max seconds between waves
min_tracks_per_wave = 1       # Min tracks elevated per wave
max_tracks_per_wave = 3       # Max tracks elevated per wave
initial_cooldown_time = 15.0  # Delay before first wave
minimum_volume = 0.00         # Volume when not elevated
```

### Visual Timeline
```
Time:  0s     15s    25s         55s    65s    85s
       |------|------|-----------|------|------|------
State: Cooldown  Wave1  Rest      Wave2  Rest   Wave3
Tracks:        [A,B]            [C]           [A]
```

---

## Volume Behavior

### Mandatory Tracks
```
target_volume = track_volume × base_volume × arrangement_multiplier
```

Always at target volume (after fade in).

### Random Tracks
```
When NOT elevated:
  target_volume = minimum_volume (0.0)

When elevated:
  target_volume = track_volume × base_volume × arrangement_multiplier
```

---

## Comparison Table

| Aspect | Mandatory | Random |
|--------|-----------|--------|
| Playback | Continuous | Intermittent |
| Volume | Always at target | Varies (min ↔ target) |
| Control | Automatic | Wave system |
| Use case | Base layers | Dynamic effects |
| `chance` param | Not used | Required |
| `interval` param | Not used | Required |

---

## Configuration Examples

### Nature Scene
```yaml
tracks:
  # Base layer - always playing
  forest_ambience:
    file: "audio/forest_base.ogg"
    type: "mandatory"
    volume: 0.5

  # Occasional bird calls
  birds:
    file: "audio/birds.ogg"
    type: "random"
    volume: 0.4
    chance: 0.5
    interval: [20, 60]

  # Rare wind gusts
  wind_gust:
    file: "audio/wind_gust.ogg"
    type: "random"
    volume: 0.6
    chance: 0.2
    interval: [10, 30]
```

### Urban Scene
```yaml
tracks:
  # Constant traffic hum
  traffic_base:
    file: "audio/traffic_loop.ogg"
    type: "mandatory"
    volume: 0.4

  # Occasional car horns
  car_horn:
    file: "audio/horn.ogg"
    type: "random"
    volume: 0.3
    chance: 0.3
    interval: [5, 15]

  # Distant sirens
  siren:
    file: "audio/siren.ogg"
    type: "random"
    volume: 0.5
    chance: 0.1
    interval: [30, 60]
```

---

## Dynamic Type Override

Arrangements can temporarily change a track's type:

```yaml
# arrangements.yaml
arrangements:
  storm:
    tracks:
      wind:
        volume: 0.9
        type: "mandatory"    # Override: wind is now constant
        fade_in: 2.0
```

When switching to another arrangement, the track reverts to its default type.

See: [[Dynamic-Reconfiguration]]
