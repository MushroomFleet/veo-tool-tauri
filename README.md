# VEO-TOOL

A desktop application for generating videos using Google's Veo 3.1 Fast model. VEO-TOOL gives you a clean, tabbed interface to every Veo 3.1 Fast feature — no coding required. Just enter your Gemini API key in Settings and start creating.

## Installation

Download the latest installer from the [Releases](https://github.com/MushroomFleet/veo-tool-tauri/releases) section:

- **Windows** — `.msi` installer
- **macOS** — `.dmg` installer

Run the installer and launch VEO-TOOL. On first launch, open **Settings** (gear icon, top right) and enter your [Gemini API key](https://aistudio.google.com/apikey).

## Features

### Text to Video
Type a detailed prompt describing your scene — subject, action, camera motion, lighting, mood — and generate a video in seconds. Choose landscape (16:9) or portrait (9:16), pick your resolution (720p, 1080p, or 4K), and set duration (4s, 6s, or 8s). Add a negative prompt to exclude unwanted elements.

### Image to Video
Upload a starting frame image or pick one from your saved gallery, then describe how it should animate. VEO-TOOL converts your still image into a moving video while preserving the look of your original frame.

### Reference Images
Supply up to 3 reference images to guide the visual style and subject consistency of your generated video. Great for maintaining character or product appearance across multiple generations.

### Frame Interpolation
Provide a first frame and a last frame, and Veo generates the video transition between them. Optionally describe the transition in a prompt for more control over the in-between motion.

### Video Extension
Extend any previously generated video by up to 7 seconds at a time. Select a source video from your gallery, describe how it should continue, and chain up to 20 extensions for long-form content.

### Help & Reference
Built-in documentation covering the Veo 3.1 Fast model, prompt writing tips, audio cue guidance (dialogue, sound effects, ambient noise), full API parameter reference, and important limits like video retention and regional restrictions.

## Gallery & Playback

All generated videos and uploaded images are saved locally in your browser's storage and persist between sessions. Every video card shows:

- Prompt summary, resolution, duration, and age
- **Play** — watch in a fullscreen modal with loop and controls
- **Save** — download as `.mp4` to your computer
- **Extend** — jump to the Extend tab with this video pre-selected
- **Delete** — remove from local storage

Videos older than 48 hours are marked as expired (they can still be played and downloaded locally, but cannot be extended via the API).

## Settings

- **API Key** — your Gemini API key, stored locally on your machine
- **Model Name** — defaults to `veo-3.1-fast-generate-preview`, changeable for future model variants
- **Region** — set to EU/UK/CH/MENA if applicable (restricts person generation options)
- **Storage** — clear all saved videos or images

## Debug Console

Press **Ctrl+F9** to toggle a built-in debug console that shows all API requests and responses. Useful for troubleshooting or inspecting what's being sent to the Veo API. The console log can be copied to clipboard.

## Key Specs

| Feature | Detail |
|---|---|
| Model | `veo-3.1-fast-generate-preview` |
| Resolutions | 720p, 1080p, 4K |
| Durations | 4s, 6s, 8s |
| Aspect Ratios | 16:9 (landscape), 9:16 (portrait) |
| Audio | Native — dialogue, SFX, ambient noise via prompt |
| Max Extensions | 20 per video |
| Video Retention | 48 hours on Google servers (local copy always available) |

---

## Citation

### Academic Citation

If you use this codebase in your research or project, please cite:

```bibtex
@software{veo_tool,
  title = {VEO-TOOL: Desktop Interface for Veo 3.1 Fast Video Generation},
  author = {Drift Johnson},
  year = {2025},
  url = {https://github.com/MushroomFleet/veo-tool-tauri},
  version = {0.5.0}
}
```

### Donate:

[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)
