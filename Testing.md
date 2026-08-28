# Testing

The box that matters for Linux is **Zorin OS / Ubuntu 24.04 family**. Windows 11 is the official desktop cut.

Public packages: [1.0.8 release](https://github.com/JMHBM/Renderbolt/releases/tag/1.0.8)

## Windows

Download [`Renderbolt-1.0.8-setup.exe`](https://github.com/JMHBM/Renderbolt/releases/download/1.0.8/Renderbolt-1.0.8-setup.exe). Play a track, confirm vis + titles + bar on the preview, Generate an MP4.

## Debian / Ubuntu / Zorin

```bash
sudo apt update
sudo apt install ./renderbolt_1.0.8_all.deb
# AMD Radeon (RX 6600M and friends):
sudo apt install mesa-va-drivers
vainfo || true
renderbolt
```

`vainfo` should list a VAProfile for H.264 encode if GPU export will kick in. If it does not, Renderbolt still finishes on CPU.

## What to poke

- Audio + still from disk, not the demo beat
- 2D and 3D, all four styles
- Color presets (Rose should not come out white)
- Generate a 16:9 1080p MP4, then a 9:16
- Progress bar and titles on the export
- VA-API vs CPU: the status line says which encoder won

## From source (optional)

`main` is 1.0.8.

```bash
sudo apt install python3-tk python3-pil python3-pil.imagetk python3-numpy ffmpeg
pip install -r desktop/requirements.txt
python3 desktop/renderbolt
```

Starter looks, `S` for PNG, and `renderbolt render --audio … --out …` live here.

## Later, not now

| When | What |
|---|---|
| After Windows + `.deb` | macOS in a VM |
| Last | RPM / Fedora / dnf |

If a test fails, open a [bug](https://github.com/JMHBM/Renderbolt/issues/new?template=bug.yml) and say Zorin 18.1.

## GPU encode (VA-API)

From `main` / 1.0.8 source:

```bash
sudo apt install mesa-va-drivers vainfo ffmpeg
# not the snap — /usr/bin/ffmpeg
python3 desktop/renderbolt --probe-gpu
```

It walks every `/dev/dri/renderD*`, prefers AMD (highest VRAM = the discrete card on laptops), and writes `~/.config/renderbolt/vaapi.log`. F1 / About in the studio shows the pick.

Override if needed: `RENDERBOLT_VAAPI_DEVICE=/dev/dri/renderD129`
