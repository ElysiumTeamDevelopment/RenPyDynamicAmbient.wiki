# Troubleshooting

Solutions to common issues with the Dynamic Ambient System.

---

## Installation Issues

### "No module named 'yaml'"

**Problem:** PyYAML is not installed.

**Solution:**
```bash
pip install pyyaml -t game/python-packages
# or
uv pip install pyyaml --target game/python-packages
```

Verify installation:
```
game/python-packages/yaml/__init__.py should exist
```

---

### "Configuration loaded" but no sound

**Problem:** System initializes but audio doesn't play.

**Check:**
1. Audio file paths are correct in `audio_assets.yaml`
2. Files exist in `game/audio/` folder
3. Files are in supported format (OGG recommended)
4. Ren'Py music volume is not muted

**Debug:**
```renpy
$ print(ambient.tracks)  # Check track configuration
$ print(ambient.is_active)  # Check if system is running
```

---

### CDS commands not recognized

**Problem:** `ambient play` causes syntax error.

**Check:**
1. `game/libs/rpda/02-rpda-cds.rpy` exists
2. Ren'Py version is 8.5.0 or higher
3. Restart Ren'Py after adding CDS file

**Workaround:** Use Python API instead:
```renpy
$ ambient.play_arrangement("scene_name")
```

---

## Audio Issues

### Tracks don't play

**Problem:** Specific tracks are silent.

**Check:**
1. Track is defined in `audio_assets.yaml`
2. Track is included in current arrangement
3. Audio file exists at specified path
4. File format is supported

**Debug:**
```renpy
python:
    track = ambient.tracks.get("track_id")
    if track:
        print(f"Playing: {track['is_playing']}")
        print(f"Channel: {track['channel']}")
        print(f"Volume: {track['current_volume']}")
    else:
        print("Track not found!")
```

---

### Volume too quiet/loud

**Problem:** Audio levels are wrong.

**Check:**
1. Track `volume` in `audio_assets.yaml`
2. Arrangement volume multiplier
3. System `base_volume`
4. Ren'Py music volume setting

**Formula:**
```
final_volume = track_volume × base_volume × arrangement_multiplier
```

**Adjust:**
```renpy
$ ambient.set_base_volume(0.7)  # System master volume
```

---

### Random tracks never play

**Problem:** Random tracks stay silent.

**Causes:**
1. Initial cooldown period (~15 seconds)
2. Low `chance` value
3. Track not in current arrangement
4. Wave system in rest period

**Debug:**
```renpy
python:
    print(f"Runtime: {ambient.get_ambient_runtime()}")
    print(f"Cooldown end: {ambient.global_cooldown_end_time}")
    print(f"Elevated count: {ambient.elevated_tracks_count}")
```

**Solution:** Wait for initial cooldown, or increase `chance` value.

---

### Audio cuts off abruptly

**Problem:** Tracks stop suddenly without fade.

**Check:**
1. `fade_out` value in track configuration
2. Using `stop_ambient(fade_out=True)`
3. Not calling `stop_ambient(fade_out=False)`

**Solution:**
```renpy
$ ambient.stop_ambient()  # Uses fade_out=True by default
```

---

### Tracks overlap between arrangements

**Problem:** Old tracks continue playing in new arrangement.

**Cause:** Not using arrangement system properly.

**Wrong:**
```renpy
# Manual track control can cause leaks
$ ambient.start_ambient()
```

**Correct:**
```renpy
# Arrangements enforce strict isolation
ambient play "new_arrangement"
```

---

## Arrangement Issues

### "Arrangement not found"

**Problem:** `Arrangement 'name' not found.`

**Check:**
1. Arrangement defined in `arrangements.yaml`
2. Spelling matches exactly (case-sensitive)
3. YAML syntax is valid
4. File is saved

**Debug:**
```renpy
$ print(list(ambient.arrangements.keys()))
```

---

### "Layer not found"

**Problem:** `Layer 'name' not found in arrangement 'scene'.`

**Check:**
1. Layer defined in current arrangement
2. Spelling matches exactly
3. Arrangement is active before setting layer

**Debug:**
```renpy
$ print(ambient.active_arrangement.layers.keys())
```

---

### Auto-transition not working

**Problem:** Arrangement doesn't switch after `duration`.

**Check:**
1. `duration` is set in arrangement
2. `auto_next` points to valid arrangement
3. System is still active

**Debug:**
```renpy
python:
    arr = ambient.active_arrangement
    if arr:
        print(f"Duration: {arr.duration}")
        print(f"Auto next: {arr.auto_next}")
```

---

## Performance Issues

### High CPU usage

**Problem:** Game slows down with ambient running.

**Causes:**
1. Too many active tracks
2. Timer accumulation
3. Large audio files

**Solutions:**
1. Limit simultaneous tracks (5-8 recommended)
2. Use compressed audio (OGG)
3. Check timer count:
   ```renpy
   $ print(len(ambient.active_timers))
   ```

---

### Memory issues

**Problem:** Memory usage grows over time.

**Check:**
1. Timer cleanup working properly
2. Not creating duplicate tracks

**Solution:**
```renpy
# Periodic cleanup (if needed)
$ ambient._cancel_all_timers()
$ ambient.load_config()
```

---

## Save/Load Issues

### Ambient state not restored

**Problem:** After loading save, ambient is wrong.

**Cause:** System state should auto-restore, but complex setups may need help.

**Solution:**
```renpy
init python:
    def after_load_callback():
        # Force reload config
        ambient.load_config()
        # Optionally restart arrangement
        if hasattr(store, 'saved_arrangement'):
            ambient.play_arrangement(store.saved_arrangement)
    
    config.after_load_callbacks.append(after_load_callback)
```

---

### Timers not working after load

**Problem:** Random tracks don't elevate after loading.

**Cause:** Threading timers can't be pickled.

**Solution:** System recreates timers in `__setstate__`. If issues persist:
```renpy
# After load, restart the volume loop
$ ambient._volume_update_loop()
```

---

## YAML Issues

### YAML syntax errors

**Problem:** Configuration fails to load.

**Common mistakes:**
```yaml
# Wrong: missing quotes on special characters
file: audio/file:name.ogg

# Correct:
file: "audio/file:name.ogg"

# Wrong: inconsistent indentation
tracks:
  track1:
    file: "a.ogg"
   volume: 0.5  # Wrong indent!

# Correct:
tracks:
  track1:
    file: "a.ogg"
    volume: 0.5
```

**Validate:** Use online YAML validator or:
```python
import yaml
with open("game/audio_assets.yaml") as f:
    yaml.safe_load(f)  # Will raise error if invalid
```

---

### Changes not taking effect

**Problem:** Modified YAML but no change in game.

**Solution:**
1. Save the YAML file
2. Reload configuration:
   ```renpy
   $ ambient.load_config()
   ```
3. Or restart Ren'Py

---

## Quick Fixes

### Reset everything

```renpy
$ ambient.stop_ambient(fade_out=False)
$ ambient._cancel_all_timers()
$ ambient.tracks.clear()
$ ambient.arrangements.clear()
$ ambient.load_config()
```

### Force stop all audio

```renpy
python:
    for channel in ambient.ambient_channels:
        renpy.music.stop(channel=channel)
    renpy.music.stop(channel="main_theme")
```

### Check system health

```renpy
python:
    print("=== Ambient System Health ===")
    print(f"Active: {ambient.is_active}")
    print(f"Tracks: {len(ambient.tracks)}")
    print(f"Arrangements: {len(ambient.arrangements)}")
    print(f"Active timers: {len(ambient.active_timers)}")
    print(f"Base volume: {ambient.base_volume}")
    if ambient.active_arrangement:
        print(f"Current arrangement: {ambient.active_arrangement.name}")
    print(f"Active layers: {ambient.active_layers}")
```

---

## Getting Help

If issues persist:

1. Check console for error messages
2. Enable debug UI: `ambient debug ui`
3. Review [[Debugging]] page
4. Check GitHub issues
5. Provide:
   - Ren'Py version
   - Error messages
   - Relevant YAML configuration
   - Steps to reproduce
