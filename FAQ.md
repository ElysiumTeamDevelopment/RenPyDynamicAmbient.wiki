# FAQ

Frequently asked questions about the Dynamic Ambient System.

---

## General Questions

### What is the Dynamic Ambient System?

A flexible audio management system for Ren'Py that allows playing multiple ambient tracks simultaneously with configurable randomness, volume control, smooth transitions, and complex audio scene arrangements.

### What Ren'Py version is required?

- **Core system:** Ren'Py 8.4+
- **CDS commands:** Ren'Py 8.5.0+

### Is it free to use?

Yes, the system is released under the MIT license. You can use it in commercial and non-commercial projects.

### Can I use it with existing projects?

Yes. See [[Migration-from-v1]] for upgrading from v1.x, or [[Installation]] for new integration.

---

## Configuration Questions

### Why YAML instead of Python?

YAML provides:
- Cleaner, more readable configuration
- Easier editing without Python knowledge
- Separation of data and logic
- Better support for complex nested structures

### Can I still use Python for configuration?

Yes, the Python API is fully available:
```renpy
$ ambient.configure_track("id", "file.ogg", "mandatory", 0.6)
$ ambient.register_arrangement("name", {"track": {"volume": 0.5}})
```

However, YAML is recommended for most use cases.

### How many tracks can I have?

The system dynamically registers channels based on track count. Practical limits:
- **Recommended:** 5-10 simultaneous tracks
- **Maximum:** Limited by system resources

More tracks = more CPU/memory usage.

### What audio formats are supported?

- **OGG Vorbis** — Recommended for all ambient
- **MP3** — Acceptable for main theme
- **WAV** — Not recommended (large files)

OGG provides best balance of quality, size, and looping support.

---

## Usage Questions

### How do I start ambient in the main menu?

**Option 1:** Use `ambient_auto_start.rpy` (automatic)

**Option 2:** Manual in your main menu screen:
```renpy
screen main_menu():
    on "show" action Function(ambient.start_with_main_theme)
    on "hide" action Function(ambient.stop_ambient)
```

### How do I switch ambient for different locations?

Define arrangements for each location:
```yaml
arrangements:
  forest:
    tracks:
      forest_base: { volume: 0.6 }
  city:
    tracks:
      traffic: { volume: 0.5 }
```

Then switch:
```renpy
ambient play "forest"
# Later...
ambient play "city"
```

### How do I add weather effects?

Use layers:
```yaml
arrangements:
  outdoor:
    tracks:
      base: { volume: 0.5 }
    layers:
      rain:
        rain_sound: { volume: 0.7 }
```

```renpy
ambient play "outdoor"
ambient layer "rain" on
```

### Can I have music and ambient at the same time?

Yes. The ambient system uses dedicated channels (`ambient_1`, `ambient_2`, etc.) separate from Ren'Py's default `music` channel. Your game music plays independently.

### How do I fade between arrangements?

```renpy
ambient play "new_arrangement" fade 3.0
```

Or in Python:
```renpy
$ ambient.play_arrangement("new_arrangement", fade_time=3.0)
```

---

## Technical Questions

### How does the wave system work?

Random tracks don't play continuously. Instead:
1. System waits for initial cooldown (~15s)
2. Determines wave size (1-3 tracks)
3. Elevates tracks based on `chance`
4. Tracks play for `interval` duration
5. Tracks lower back to minimum
6. Rest period before next wave

See [[Wave-System]] for details.

### What is "strict isolation"?

When you switch arrangements, only tracks defined in the new arrangement play. Tracks from the previous arrangement automatically stop. This prevents audio "leaking" between scenes.

### How are volumes calculated?

```
final_volume = track_base_volume × system_base_volume × arrangement_multiplier
```

Example:
- Track volume: 0.8
- Base volume: 0.7
- Arrangement multiplier: 0.5
- Final: 0.8 × 0.7 × 0.5 = 0.28

### Does it work with save/load?

Yes. The system implements `__getstate__` and `__setstate__` for proper serialization. Timers are recreated after loading.

### Can I have multiple ambient systems?

The default setup creates one global `ambient` instance. You could create additional instances, but this is not recommended and may cause channel conflicts.

---

## Troubleshooting Questions

### Why don't random tracks play?

1. **Initial cooldown:** Wait ~15 seconds after start
2. **Low chance:** Increase `chance` value
3. **Not in arrangement:** Add track to arrangement
4. **Wave system:** May be in rest period

### Why is there no sound?

1. Check audio file paths
2. Verify files exist
3. Check Ren'Py volume settings
4. Ensure system is active: `print(ambient.is_active)`

### Why do tracks overlap?

Use arrangements instead of manual track control:
```renpy
# Wrong - can cause overlap
$ ambient.start_ambient()

# Correct - strict isolation
ambient play "arrangement_name"
```

### How do I debug issues?

```renpy
ambient debug info    # Basic state
ambient debug tracks  # All track details
ambient debug ui      # Visual overlay
```

See [[Debugging]] for more.

---

## Feature Questions

### Can I trigger sounds on events?

Random tracks are controlled by the wave system. For event-triggered sounds, use Ren'Py's standard audio:
```renpy
play sound "audio/event.ogg"
```

Or make a track mandatory in a specific arrangement.

### Can I crossfade between arrangements?

Yes, use the `fade` parameter:
```renpy
ambient play "new_scene" fade 5.0
```

### Can I have intro → loop patterns?

Yes, use auto-transitions:
```yaml
arrangements:
  intro:
    duration: 10.0
    auto_next: "loop"
    tracks:
      intro_music: { volume: 0.8 }
  loop:
    tracks:
      loop_music: { volume: 0.7 }
```

### Can I change track behavior dynamically?

Yes, arrangements can override track parameters:
```yaml
arrangements:
  storm:
    tracks:
      wind:
        type: "mandatory"  # Was random, now constant
        volume: 0.9
```

See [[Dynamic-Reconfiguration]].

---

## Best Practices Questions

### How should I organize audio files?

```
audio/
├── ambient/
│   ├── forest_base.ogg
│   └── city_traffic.ogg
├── effects/
│   ├── birds.ogg
│   └── thunder.ogg
└── music/
    └── main_theme.mp3
```

### How many arrangements should I have?

Create arrangements for:
- Each distinct location
- Time-of-day variations
- Special scenes (tension, combat)

Start simple, add more as needed.

### Should I use CDS or Python API?

**Use CDS for:**
- Simple, linear scripts
- Quick prototyping
- Cleaner readability

**Use Python API for:**
- Complex conditional logic
- Dynamic arrangement names
- Integration with game systems

### How do I optimize performance?

1. Limit simultaneous tracks (5-8)
2. Use OGG format
3. Keep audio files reasonably sized
4. Don't create too many arrangements with overlapping tracks
