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
