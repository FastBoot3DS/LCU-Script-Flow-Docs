# Audio (`Sound`, `Speech`, `Track`)

Script Flow provides several audio types for sound effects, 3D listeners, dialogue/speech, and layered music:

- `Sound` (ID `16`, `SoundPlaceable*`) — Placed 3D sound object
- `SoundListener` (ID `17`, `NuSoundListener`) — 3D audio listener
- `Speech` (ID `18`, `SVarSpeech`) — Dialogue / conversation audio
- `SpeechPack` (ID `19`, `SVarSpeechPack`) — Dialogue `.PAK` container with multiple sound entries
- `SpeechStream` (ID `20`, `NuSmartPtr<Track>`) — Streamed dialogue/audio track from a file path
- `TrackBank` (ID `22`, `NuSmartPtr<TrackBank>`) — Music track bank grouping `Track`s by layer/context
- `Track` (ID `23`, `NuSmartPtr<Track>`) — Individual music/audio track

---

## Sounds & Listeners

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `Sound()` | `Text` name | `Sound` | Looks up a `Sound` by name |
| `Sound()` | `Text` name, `Number` param | `Character` | Sound lookup/helper returning a `Character` |
| `Sound_Start()` | `Sound` | — | Starts playing the specified `Sound` |
| `Sound_Stop()` | `Sound` | — | Stops the specified `Sound` |
| `Play2DSound()` | `Text` name | — | Plays a non-positional 2D sound effect by name |
| `SoundListener()` | `Character` char | `SoundListener` | Creates/gets a `SoundListener` attached to `char` |
| `SoundListener_SetFocusPositionEnabled()` | `SoundListener`, `Bool` enable | — | Enables or disables focus-position listening |

---

## Speech

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `Speech()` | `Text` name | `Speech` | Creates/looks up a `Speech` entry by name |
| `Speech()` | `SpeechPack` pack, `Text` name | `Speech` | Creates a `Speech` entry from a `SpeechPack` |
| `Speech_Load()` | `Speech` | — | Loads the `Speech` audio data |
| `Speech_IsLoaded()` | `Speech` | `Bool` | Returns `true` if the `Speech` is loaded |
| `Speech_Play()` | `Speech` | — | Plays the `Speech` |
| `Speech_Stop()` | `Speech` | — | Stops the `Speech` |
| `Speech_IsPlaying()` | `Speech` | `Bool` | Returns `true` if the `Speech` is currently playing |
| `Speech_Release()` | `Speech` | — | Releases loaded `Speech` resources |
| `Speech_GetDuration()` | `Speech` | `Number` | Returns total duration in seconds |
| `Speech_GetPlaybackTime()` | `Speech` | `Number` | Returns current playback time in seconds |
| `Speech_SetCharacter()` | `Speech`, `Character` char | — | Associates a speaking `Character` with the `Speech` |
| `Speech_SetFalloff()` | `Speech`, `Number` minDist, `Number` maxDist | — | Sets 3D distance falloff for the `Speech` |
| `Speech_SetDuckingScale()` | `Speech`, `Number` scale | — | Sets audio ducking scale while playing |
| `Speech_SetOutputDevice()` | `Speech`, `Text` device | — | Sets the target output device |
| `ShowSpeechIcon()` | `Character` char, `Bool` show | — | Shows or hides a speech icon above `char` |
| `ToggleSpeechBubble()` | `Bool` show | — | Toggles speech bubbles |

---

## SpeechPacks & SpeechStreams

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `SpeechPack()` | `Text` name | `SpeechPack` | Opens/references a `SpeechPack` by name |
| `SpeechPack_Load()` | `SpeechPack` | — | Loads the `SpeechPack` |
| `SpeechPack_IsLoaded()` | `SpeechPack` | `Bool` | Returns `true` if the `SpeechPack` is loaded |
| `SpeechPack_GetSpeech()` | `SpeechPack` | `Speech` | Retrieves a `Speech` from the `SpeechPack` |
| `SpeechPack_Release()` | `SpeechPack` | — | Releases the `SpeechPack` |
| `SpeechStream()` | `Text` filePath | `SpeechStream` | Creates a streamed track from an audio file path |
| `SpeechStream_Cue()` | `SpeechStream` | — | Cues the stream for playback |
| `SpeechStream_IsCued()` | `SpeechStream` | `Bool` | Returns `true` if the stream is cued and ready |
| `SpeechStream_GetSpeech()` | `SpeechStream` | `Speech` | Wraps the cued stream as a playable `Speech` |
| `SpeechStream_Close()` | `SpeechStream` | — | Closes the `SpeechStream` |

---

## Music (`Track` & `TrackBank`)

| Action | Inputs | Output | Description |
| :--- | :--- | :--- | :--- |
| `Track()` | `Text` name | `Track` | Loads/references a music `Track` by name |
| `TrackBank()` | `Text` name | `TrackBank` | Loads/references a `TrackBank` by name |
| `SetTrack()` | `Track`, `Text` trackClass | — | Assigns `Track` to a music layer (`"Ambience"`, `"Action"`, or `"Quiet"`) |
| `SetTrackBank()` | `TrackBank` | — | Sets the active `TrackBank` |
| `ClearTrackBank()` | — | — | Clears the active `TrackBank` |
| `PlayActionMusic()` | `Bool` enable | — | Switches action music on or off |

---

## Example

```sf
SpeechStream stream("audio/dialogue/intro.ogg");
Speech line;

State PlayDialogue() {
    Actions {
        stream.Cue();

        while (!stream.IsCued()) {
            Wait();
        }

        line = stream.GetSpeech();
        line.Play();

        while (line.IsPlaying()) {
            Wait();
        }

        stream.Close();
    }
}

PlayDialogue();
```
