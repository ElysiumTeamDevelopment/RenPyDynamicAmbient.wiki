# Layers

Layers are optional track groups within an arrangement that can be dynamically enabled or disabled.

---

## Concept

Layers allow you to:
- Add/remove sounds without changing arrangements
- Create dynamic, reactive soundscapes
- Build complex audio scenes from simple components

Think of layers as "overlays" on top of your base arrangement.

---

## Defining Layers

Layers are defined within arrangements in `arrangements.yaml`:

```yaml
arrangements:
  outdoor_scene:
    tracks:
      # Base tracks - always active in this arrangement
      nature_base: { volume: 0.5 }
      birds: { volume: 0.4 }
    
    layers:
      # Optional layers
      rain:
        rain_sound: { volume: 0.7 }
        rain_drops: { volume: 0.4 }
      
      wind:
        wind_strong: { volume: 0.6 }
        leaves_rustling: { volume: 0.4 }
      
      night:
        crickets: { volume: 0.5 }
        owl: { volume: 0.3 }
```

---

## Controlling Layers

### Using CDS

```renpy
# Enable layer
ambient layer "rain" on

# Disable layer
ambient layer "rain" off

# With fade time
ambient layer "rain" on fade 3.0
ambient layer "rain" off fade 2.0
```

### Using Python API

```renpy
# Enable layer
$ ambient.set_layer("rain", True)

# Disable layer
$ ambient.set_layer("rain", False)

# With fade time
$ ambient.set_layer("rain", True, fade_time=3.0)
$ ambient.set_layer("rain", False, fade_time=2.0)
```

---

## Layer Behavior

### Activation
When a layer is activated:
1. Layer tracks are added to the active track pool
2. Tracks fade in to their configured volumes
3. Random tracks join the wave system

### Deactivation
When a layer is deactivated:
1. Layer tracks fade out
2. Tracks are removed from the active pool
3. Tracks stop participating in waves

### Multiple Layers
Multiple layers can be active simultaneously:

```renpy
ambient play "outdoor_scene"
ambient layer "rain" on
ambient layer "wind" on
# Both rain AND wind layers are now active
```

---

## Layer Track Merging

When a track appears in both base and layer, the layer configuration wins:

```yaml
arrangements:
  scene:
    tracks:
      wind: { volume: 0.4 }  # Base volume
    
    layers:
      storm:
        wind: { volume: 0.9 }  # Override when storm active
```

```renpy
ambient play "scene"
# wind at 0.4

ambient layer "storm" on
# wind now at 0.9

ambient layer "storm" off
# wind back to 0.4
```

---

## Layer Configuration Options

Layer tracks support all the same parameters as arrangement tracks:

```yaml
layers:
  intense:
    some_track:
      volume: 0.9
      type: "mandatory"      # Override type
      fade_in: 1.0           # Override fade
      fade_out: 0.5
      play_chance: 0.8       # For random tracks
      min_duration: 10
      max_duration: 30
```

---

## Common Patterns

### Weather Layers

```yaml
arrangements:
  outdoor:
    tracks:
      ambient_base: { volume: 0.5 }
    
    layers:
      drizzle:
        rain_light: { volume: 0.4 }
      
      rain:
        rain_medium: { volume: 0.6 }
        puddle_drops: { volume: 0.3 }
      
      storm:
        rain_heavy: { volume: 0.8 }
        thunder: { volume: 0.7 }
        wind: { volume: 0.6 }
```

```renpy
# Weather progression
ambient play "outdoor"

"Light rain begins..."
ambient layer "drizzle" on fade 3.0

"The rain intensifies..."
ambient layer "drizzle" off fade 1.0
ambient layer "rain" on fade 2.0

"A storm rolls in!"
ambient layer "rain" off fade 1.0
ambient layer "storm" on fade 2.0
```

### Tension Layers

```yaml
arrangements:
  exploration:
    tracks:
      ambient: { volume: 0.5 }
    
    layers:
      unease:
        drone_low: { volume: 0.3 }
      
      danger:
        drone_high: { volume: 0.5 }
        heartbeat: { volume: 0.3 }
      
      combat:
        combat_music: { volume: 0.7, type: "mandatory" }
```

### Time-of-Day Layers

```yaml
arrangements:
  forest:
    tracks:
      forest_base: { volume: 0.5 }
    
    layers:
      morning:
        morning_birds: { volume: 0.6 }
        dew_drops: { volume: 0.2 }
      
      midday:
        insects: { volume: 0.4 }
        heat_haze: { volume: 0.2 }
      
      evening:
        crickets: { volume: 0.5 }
        sunset_birds: { volume: 0.3 }
      
      night:
        night_insects: { volume: 0.4 }
        owl: { volume: 0.3 }
```

### Activity Layers

```yaml
arrangements:
  cafe:
    tracks:
      cafe_ambience: { volume: 0.5 }
    
    layers:
      busy:
        crowd_chatter: { volume: 0.6 }
        dishes_clinking: { volume: 0.4 }
      
      quiet:
        soft_music: { volume: 0.3 }
      
      closing:
        chairs_stacking: { volume: 0.4 }
        cleanup: { volume: 0.3 }
```

---

## Layer State Tracking

### Check Active Layers

```python
# In Python
for layer_name in ambient.active_layers:
    print(f"Active: {layer_name}")

# Check specific layer
if "rain" in ambient.active_layers:
    print("It's raining")
```

### Layer Availability

Layers are only available in the current arrangement:

```renpy
ambient play "outdoor"
ambient layer "rain" on      # Works - "rain" defined in "outdoor"

ambient play "indoor"
ambient layer "rain" on      # Warning - "rain" not in "indoor"
```

---

## Best Practices

### Layer Naming
- Use descriptive names: `rain`, `storm`, `tension`
- Group related layers: `weather_rain`, `weather_storm`
- Keep names consistent across arrangements

### Layer Design
- Keep layers focused on one concept
- Don't put too many tracks in one layer
- Consider how layers combine

### Performance
- Limit simultaneous active layers
- Use appropriate fade times
- Monitor total track count

### Transitions
- Use fade times for smooth transitions
- Disable old layer before enabling new one (for exclusive layers)
- Or overlap for crossfade effect

---

## Troubleshooting

### "Layer not found"
```
Layer 'rain' not found in arrangement 'indoor'.
```
- Check layer is defined in current arrangement
- Verify spelling matches exactly

### Layer tracks not playing
- Ensure arrangement is active first
- Check track is defined in `audio_assets.yaml`
- Verify audio file exists

### Unexpected volume
- Check for track overlap between base and layer
- Layer volume overrides base volume
- Multiple layers can stack volumes
