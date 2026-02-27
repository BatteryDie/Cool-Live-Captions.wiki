Cool Live Captions can capture audio from different sources via the menubar:

`Audio Sources -> Desktop Audio`  
`Audio Sources -> Microphone`  
`Audio Sources -> Select Application -> (App list)`

The available capture methods and underlying audio APIs vary by OS.

## Linux

**Audio API:** PipeWire (capture + app routing)

### Desktop Audio
Captures system output (“what you hear”) via PipeWire.
`PW_KEY_MEDIA_CLASS=Audio/Sink` (monitor/loopback), stream target via `target.object`.

### Microphone
Captures the default microphone input via PipeWire.
`PW_KEY_MEDIA_CLASS=Audio/Source` (default source).

### Select Application
Captures audio from a specific application using PipeWire stream/node targeting.
`PW_KEY_MEDIA_CLASS=Stream/Output/Audio`, target via `target.object` (node name preferred; node id fallback).

Notes:
- The list typically shows applications that are currently producing audio.
- If the list is empty, start playing audio in the target app and hit `Refresh list` again.

## Windows

**Audio API:** WASAPI (Windows Audio Session API)

### Desktop Audio
Captures system output using **WASAPI loopback** (`AUDCLNT_STREAMFLAGS_LOOPBACK`).

### Microphone
Captures microphone input using **WASAPI capture** (default capture endpoint).

### Select Application
Captures audio from a specific application using **WASAPI process loopback** (per-app loopback capture via `VIRTUAL_AUDIO_DEVICE_PROCESS_LOOPBACK` + `ActivateAudioInterfaceAsync`).

Notes:
- The list is built from active Windows audio sessions, so apps usually appear only while they’re playing audio.
- Process loopback support depends on the Windows version/build.

## macOS

Coming Soon