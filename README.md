# Engine-DJ-CES

A custom stems engine for Engine DJ Desktop on Windows. It replaces the built-in stem separation with newer open models. You still create and export stems in Engine DJ as usual.

> **Unofficial project.** Not affiliated with or supported by Engine DJ, Denon DJ or inMusic. It changes a file in your Engine DJ installation, so back up your library first and use it at your own risk.

## How it works

Engine DJ runs a separate program, `stems-processor.exe`, to create stems. This project renames the original and puts a small replacement in its place. The replacement passes the audio to a local Python service:

1. **Vocals:** Mel-Band RoFormer (`vocals_mel_band_roformer`)
2. **Drums, bass and melody:** Demucs (`htdemucs_ft`), run on what remains after the vocals are removed
3. **Vocal recovery:** any vocals Demucs finds in the remainder are added back to the vocal stem

Engine DJ then saves the stems in its own format. Separation runs entirely on your PC, and your audio isn't uploaded.

## Requirements

- Windows, 64-bit
- Engine DJ Desktop, with its original stems engine installed (create stems for one track first)
- About 10 GB of free disk space (estimate)
- An internet connection for setup
- Optional: an NVIDIA GPU, strongly recommended for speed

Python 3.12, FFmpeg and the models are installed during setup.

### Speed

Developer's measurements for 30 seconds of audio (RTX 5070 Ti, Ryzen 7 9700X):

| Device | Time |
|---|---:|
| NVIDIA GPU | 9.8 s |
| CPU | 59.4 s |

## Installation

1. Download the repository and extract it to a permanent folder, such as `C:\Engine-DJ-CES`. The installed engine relies on this folder, so don't move or delete it.
2. Close Engine DJ.
3. Run `stems-lab\switch-app\StemsEngineSwitch.exe`.
4. Click **Set up Custom Engine (first run)**. The window may say "Not Responding" while several GB download. Leave it running. If setup fails, it is safe to run again.
5. Set **Apply to** to **Engine DJ (live install)**.
6. Click **Set up ORIGINAL stems**. This records the original engine without changing any Engine DJ files.
7. Click **Use CUSTOM stems** and check that it says "in use now".

Leave **Force** off for normal use.

## Usage

1. In Engine DJ, right-click a track and choose **Create stems**.
2. Wait for it to finish, then export with Sync Manager.
3. Listen to each stem on your hardware before performing.

Tracks that already have stems are not redone automatically.

## Updating Engine DJ

**Click "Use ORIGINAL stems" before every Engine DJ update.**

If an update installs a new stock engine while the custom engine is active, either switch button can delete the new engine and leave only the older one.

If the update includes a new stock engine, record it before switching back to custom. With Engine DJ closed, run this from the repository folder:

```powershell
powershell -ExecutionPolicy Bypass -File stems-lab\engine-switch.ps1 -Target live -Engine adopt -Force
```

Only run this after switching to the original engine **before** the update.

## Uninstalling

1. Close Engine DJ.
2. Click **Use ORIGINAL stems** and check that it says "in use now".
3. Delete the project folder.

Python 3.12 and some model files may remain in your user profile. Stems you have already created are not removed.

## Troubleshooting

Logs are stored in two places:

| Log | Location |
|---|---|
| Replacement processor | `%LOCALAPPDATA%\AIR Music Technology\EnginePrime\bin\stems-shim-*.log` |
| Separation service | `stems-lab\engine\engine.log` |

| Problem | What to check |
|---|---|
| Stems sound the same as before | The track may have old stems, or the original engine was used. Look for `custom mode` or `delegating` in the newest `stems-shim` log. |
| All stems are silent | The custom engine failed during the job. Look for `FATAL` in the `stems-shim` log, then check `engine.log`. |
| Separation is slow | Look for `[device] cuda` or `[device] cpu` in `engine.log`. |
| The switch won't run | Close Engine DJ and try again. |

## Known limitations

- Windows only.
- Engine DJ updates can replace the custom engine or break compatibility.
- A failed job can produce silent stems, even if Engine DJ shows the track as finished.
- Setup does not check the `uv` installer or vocal model against a known checksum.
- Compatibility has not been confirmed for every Engine DJ version or hardware model.

## Further documentation

- [Engine switch and technical details](stems-lab/README-ENGINE-SWITCH.md)
- [Model comparison](stems-lab/COMPARE.md)
- [Processor protocol](stems-lab/PROTOCOL.md)

## Credits

- [Demucs](https://github.com/adefossez/demucs)
- [python-audio-separator](https://github.com/karaokenerds/python-audio-separator)
- Mel-Band RoFormer vocal model by Kimberley Jensen

## Licence

No licence file is currently included. Contact the repository owner before redistributing or reusing the code.
