Audio support in `raptor` is held simple-enough to be adopted quickly and powerful-enough to support at least different channels with independent volume.

The audio functions here do not have listener positions or any 3D feature you might desire, but for a 2D game they might be sufficient. However, audio is not the core-strength of raptor but I wanted to provide at least something, that does _more than the basic audio functions of GameMaker_.

For `raptor` audio, no classes or constructors are involved. It is implemented as a series of global functions, so you have it at hand all the time.

## raptor sound channels
There are _five audio channels available_ in raptor, each with its own independent _volume_ and _enabled_ state (muting).<br/>
In addition, there's a 6th volume setting, the _master volume_, which is a multiplier to all other channels, so can evenly increase or decrease all of them by modifying a single value.

> [!TIP]
> All volume values are normalized percentage values ranging from `0...1`, where 0 means silent and 1 means 100% volume.<br/>
> You can access each of the channel's volume settings and their enabled-state through the `AUDIOSETTINGS` macro.
> This macro is also included in the `GAMESETTINGS` by default, so your audio settings are saved, whenever you invoke `save_settings()`


|Channel|AUDIOSETTINGS|Best used for|
|---|---|---|
|master|`.master_volume`|The multiplier for all other channels. Defaults to `1.0`|
|Ambience|`.ambience_enabled`<br/>`.ambience_volume`|Your ambience sounds (atmosphere, wind, insects, water, etc).<br/>This is also used by _room_default_audio_ functions (see below)|
|Music|`.music_enabled`<br/>`.music_volume`|Your background music.<br/>This is also used by _room_default_audio_ functions (see below)|
|Sound|`.sound_enabled`<br/>`.sound_volume`|Your action sounds (footsteps, weapons, shots, explosions,...)|
|Ui|`.ui_enabled`<br/>`.ui_volume`|Your ui sounds (Button clicks, opening/closing of windows, ...)|
|Voice|`.voice_enabled`<br/>`.voice_volume`|Your talking characters and story tellers|

> [!TIP]
> You may modify any of the volume/enabled settings any time in your game, however, for the _ongoing streams_ (_Ambience_ and _Music_), you need to invoke `update_audio_volume()` after changing a setting to apply the new values to the running streams.

## How to use the audio channels
For each of the channels, there is a `play_*` function available:
```
* play_ui_sound(snd, gain = 1.0, pitch = 1.0, offset = 0, listener_mask = -1, priority = 7)
* play_voice   (snd, gain = 1.0, pitch = 1.0, offset = 0, listener_mask = -1, priority = 7)
* play_sound   (snd, gain = 1.0, pitch = 1.0, offset = 0, listener_mask = -1, priority = 7)
* play_music   (snd, gain = 1.0, pitch = 1.0, offset = 0, listener_mask = -1, priority = 7)
* play_ambience(snd, gain = 1.0, pitch = 1.0, offset = 0, listener_mask = -1, priority = 7)
```


The three normally most acive channels (ambience, music and sound)