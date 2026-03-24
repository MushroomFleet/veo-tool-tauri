# VEO-TOOL

<!-- TINS Specification v1.0 -->
<!-- ZS:COMPLEXITY:HIGH -->
<!-- ZS:PRIORITY:HIGH -->
<!-- ZS:PLATFORM:WEB -->
<!-- ZS:LANGUAGE:TYPESCRIPT -->

---

## Description

VEO-TOOL is a local development web application built with Vite + React + TypeScript that provides a unified, tabbed interface to all Veo 3.1 Fast video generation features via the Google Gemini API. It is designed for developers, creatives, and AI practitioners who want to experiment with and prototype Veo-powered workflows without writing backend code.

The app encapsulates every Veo 3.1 Fast input mode — text-to-video, image-to-video, reference image generation, first/last frame interpolation, and video extension — in a single, locally-run interface. All image uploads and generated video outputs are persisted using IndexedDB, presented in card-based gallery grids, and remain available between sessions. A dedicated Help tab surfaces the full Veo prompt guide and parameter reference inline.

VEO-TOOL is strictly a local tool: the API key is loaded from a `.env` file, all storage is browser-side (IndexedDB), and there is no backend, authentication system, or cloud persistence layer.

---

## Functionality

### Tab Layout — Top-Level Navigation

```
+----------------------------------------------------------------------+
|  🎬 VEO-TOOL                                          [⚙ Settings]  |
+----------------------------------------------------------------------+
| [Text→Video] [Img→Video] [Ref Images] [Interpolate] [Extend] [Help] |
+----------------------------------------------------------------------+
|                                                                      |
|   [Active Tab Content — full width below nav]                        |
|                                                                      |
+----------------------------------------------------------------------+
|  Output Gallery (shared, pinned to bottom of active generation tab)  |
|  [card] [card] [card] [card] ...                                     |
+----------------------------------------------------------------------+
```

Six tabs are always visible in the top navigation bar:
1. **Text → Video** — generate video from a text prompt
2. **Img → Video** — animate a starting frame image
3. **Ref Images** — generate video using up to 3 reference asset images
4. **Interpolate** — generate video from a first frame + last frame pair
5. **Extend** — extend a previously generated Veo video
6. **Help** — inline documentation, prompt guide, and parameter reference

A persistent **Settings** modal (gear icon, top right) allows the user to enter/update their Gemini API key, which is stored in `localStorage` as a fallback if the `.env` variable is absent.

---

### Tab 1 — Text → Video

```
+---------------------------------------------------------------------+
|  Prompt                                                             |
|  +---------------------------------------------------------------+  |
|  | textarea — max 1024 chars, shows char counter                 |  |
|  +---------------------------------------------------------------+  |
|                                                                     |
|  Negative Prompt (optional)                                         |
|  [________________________________]                                 |
|                                                                     |
|  Aspect Ratio     Resolution        Duration                        |
|  [16:9 ▾]         [720p ▾]           [8s ▾]                         |
|                                                                     |
|  [  Generate Video  ]   ← disabled while loading                   |
+---------------------------------------------------------------------+
|  STATUS AREA — idle / submitting / polling (elapsed timer) / error  |
+---------------------------------------------------------------------+
|  OUTPUT GALLERY — card grid, newest first                           |
+---------------------------------------------------------------------+
```

**Behaviour:**
- Prompt textarea is required. Submit button disabled if empty or while a job is running.
- Character counter displays `{n}/1024` below the textarea. Text beyond 1024 chars is prevented.
- Negative prompt: single-line text input, optional. Placeholder: `"Describe elements to exclude (no negation words)"`.
- Aspect Ratio options: `16:9` (default), `9:16`.
- Resolution options: `720p` (default), `1080p`, `4K`. Selecting `1080p` or `4K` locks Duration to `8s` and shows a tooltip: `"1080p and 4K require 8s duration"`.
- Duration options: `4s`, `6s`, `8s` (default). If resolution is `1080p` or `4K`, only `8s` is selectable.
- On submit: job is submitted to the Veo API. Status area transitions: `idle → submitting → polling (elapsed Xs) → done / error`.
- On done: result video is saved to IndexedDB VideoGallery. The Output Gallery re-renders with the new card at position 0.
- On error: error message displayed in the status area with a retry button.

---

### Tab 2 — Img → Video

```
+---------------------------------------------------------------------+
|  Starting Frame Image                                               |
|  +------------------------------+                                   |
|  | Drop zone / browse button    |  [OR] [Pick from Image Gallery ▾] |
|  | Shows thumbnail on selection |                                   |
|  +------------------------------+                                   |
|                                                                     |
|  Prompt (describe the animation)                                    |
|  [textarea — 1024 char max]                                         |
|                                                                     |
|  Aspect Ratio     Resolution        Duration                        |
|  [16:9 ▾]         [720p ▾]           [8s ▾]                         |
|                                                                     |
|  [  Animate Image  ]                                                |
+---------------------------------------------------------------------+
|  STATUS AREA                                                        |
+---------------------------------------------------------------------+
|  OUTPUT GALLERY                                                     |
+---------------------------------------------------------------------+
```

**Behaviour:**
- Image upload: accepts `image/png`, `image/jpeg`, `image/webp`. Max 20 MB. On upload, the image is converted to base64 and saved to IndexedDB ImageGallery before being used. A thumbnail preview replaces the drop zone.
- "Pick from Image Gallery" dropdown opens a mini modal showing the IndexedDB ImageGallery grid. User clicks a thumbnail to select it as the starting frame.
- `personGeneration` is fixed to `allow_adult` when an image input is provided (per API constraint) — this is enforced silently, not surfaced in the UI.
- All other controls identical to Tab 1.

---

### Tab 3 — Ref Images

```
+---------------------------------------------------------------------+
|  Reference Images (1–3)                                             |
|  +----------+  +----------+  +----------+                          |
|  | Ref 1    |  | Ref 2    |  | Ref 3    |                          |
|  | drop/pick|  | drop/pick|  | drop/pick|                          |
|  | [×clear] |  | [×clear] |  | [×clear] |                          |
|  +----------+  +----------+  +----------+                          |
|  Each slot: drop zone or [Pick from Image Gallery]                  |
|                                                                     |
|  Prompt (describe the video)                                        |
|  [textarea — 1024 char max]                                         |
|                                                                     |
|  Aspect Ratio                                                       |
|  [16:9 ▾]    ← Duration locked to 8s (shown as static label)       |
|                                                                     |
|  [  Generate with References  ]   ← requires at least 1 ref image  |
+---------------------------------------------------------------------+
|  STATUS AREA                                                        |
+---------------------------------------------------------------------+
|  OUTPUT GALLERY                                                     |
+---------------------------------------------------------------------+
```

**Behaviour:**
- Up to 3 reference image slots. Each slot independently accepts a file upload or a pick from the ImageGallery.
- Uploaded images are saved to IndexedDB ImageGallery before use.
- Each slot has an `×` clear button to remove that reference.
- Submit requires at minimum: 1 reference image + a non-empty prompt.
- Duration is always `8s` when reference images are used — shown as a static label, not a dropdown.
- `referenceType` is always `"asset"` (not exposed in UI).
- Resolution fixed to `720p` for reference image generation (per API constraint).

---

### Tab 4 — Interpolate

```
+---------------------------------------------------------------------+
|  First Frame                    Last Frame                          |
|  +---------------------+        +---------------------+            |
|  | drop zone / pick    |        | drop zone / pick    |            |
|  | shows thumbnail     |        | shows thumbnail     |            |
|  +---------------------+        +---------------------+            |
|                                                                     |
|  Prompt (optional — describe the transition)                        |
|  [textarea — 1024 char max]                                         |
|                                                                     |
|  Aspect Ratio                                                       |
|  [16:9 ▾]    ← Duration locked to 8s                               |
|                                                                     |
|  [  Interpolate Frames  ]   ← requires both frames                 |
+---------------------------------------------------------------------+
|  STATUS AREA                                                        |
+---------------------------------------------------------------------+
|  OUTPUT GALLERY                                                     |
+---------------------------------------------------------------------+
```

**Behaviour:**
- Two independent image upload slots: First Frame and Last Frame. Each accepts upload or gallery pick.
- Uploaded images are saved to IndexedDB ImageGallery before use.
- Prompt is optional for interpolation (the API accepts an empty string).
- Duration locked to `8s` — shown as a static label.
- Submit requires both frames populated.

---

### Tab 5 — Extend

```
+---------------------------------------------------------------------+
|  Source Video                                                       |
|  +------------------------------+                                   |
|  | Pick from Video Gallery ▾    |  (only Veo-generated videos)     |
|  | Shows video thumbnail/name   |                                   |
|  +------------------------------+                                   |
|                                                                     |
|  Extension Prompt (describe continuation)                           |
|  [textarea — 1024 char max, required]                               |
|                                                                     |
|  Resolution locked: 720p  |  Duration locked: 8s                   |
|                                                                     |
|  [  Extend Video  ]   ← requires source video + prompt             |
+---------------------------------------------------------------------+
|  STATUS AREA                                                        |
+---------------------------------------------------------------------+
|  OUTPUT GALLERY                                                     |
+---------------------------------------------------------------------+
```

**Behaviour:**
- Source video is always picked from the Video Gallery (IndexedDB). No external file upload — only Veo-generated videos are valid.
- The gallery picker shows a modal with all stored videos as cards. Each card shows thumbnail frame, name, duration, and creation date.
- Resolution locked to `720p` and duration locked to `8s` — shown as static labels.
- The result video from extension is saved to IndexedDB VideoGallery tagged with `{ isExtension: true, sourceVideoId: string }`.
- A video can be extended up to 20 times (stored as `extensionCount` on the VideoRecord). If `extensionCount >= 20`, the video is visually marked "Max extensions reached" in the gallery and excluded from the picker.
- Videos older than 2 days show a "Expired — may be unavailable" warning badge in the gallery.

---

### Tab 6 — Help

```
+---------------------------------------------------------------------+
|  VEO-TOOL Help & Reference                                          |
|                                                                     |
|  [Model Overview] [Prompt Guide] [Audio Guide] [Parameters] [Tips]  |
|  (sub-tabs within Help)                                             |
+---------------------------------------------------------------------+
|  Help sub-tab content — rendered markdown / structured tables       |
+---------------------------------------------------------------------+
```

**Help sub-tabs:**

**Model Overview** — Model card: `veo-3.1-fast-generate-preview`, capabilities table, resolution/duration/ratio matrix, feature comparison vs Veo 3 / Veo 2.

**Prompt Guide** — Writing basics: Subject, Action, Style, Camera Motion, Composition, Focus, Ambiance. Simple vs detailed prompt comparison examples. Negative prompt rules (no negation words). Extension prompt tips.

**Audio Guide** — Dialogue cues (use quotes), SFX cues (explicit description), ambient noise description. Audio safety filter note.

**Parameters** — Full API parameters table: `prompt`, `aspectRatio`, `durationSeconds`, `resolution`, `personGeneration`, `negativePrompt`, `referenceImages`, `lastFrame`, `video`. Includes types, defaults, and constraint notes.

**Tips** — Latency expectations (11s–6min), video retention (2 days), SynthID watermarking, regional restrictions, extension limits (20×, 141s max input), resolution constraints.

---

### Output Gallery (Video Gallery)

Displayed below the generation controls on each generation tab and as a full-page view accessible via a "View All" link. Also accessible via the Settings modal as a standalone gallery route.

```
+----------------------------------------------------------------------+
|  Output Gallery                     [Filter ▾]  [Sort: Newest ▾]    |
+----------------------------------------------------------------------+
|  +----------+  +----------+  +----------+  +----------+             |
|  | 🎬        |  | 🎬        |  | 🎬        |  | 🎬        |            |
|  | video     |  | video     |  | video     |  | video     |            |
|  | thumb     |  | thumb     |  | thumb     |  | thumb     |            |
|  |-----------|  |-----------|  |-----------|  |-----------|            |
|  | prompt    |  | prompt    |  | prompt    |  | prompt    |            |
|  | truncated |  | truncated |  | truncated |  | truncated |            |
|  | 720p·8s   |  | 1080p·8s  |  | 720p·4s   |  | 720p·6s   |            |
|  | 2min ago  |  | 5min ago  |  | 1hr ago   |  | 1day ago  |            |
|  | [▶ Play]  |  | [▶ Play]  |  | [▶ Play]  |  | [⚠ Exp]   |            |
|  | [⬇ Save]  |  | [⬇ Save]  |  | [⬇ Save]  |  | [⬇ Save]  |            |
|  | [🗑 Del]  |  | [🗑 Del]  |  | [🗑 Del]  |  | [🗑 Del]  |            |
|  | [↗ Extend]|  | [↗ Extend]|  | [↗ Extend]|  |           |            |
|  +----------+  +----------+  +----------+  +----------+             |
+----------------------------------------------------------------------+
```

**VideoCard actions:**
- **▶ Play** — opens a modal with a `<video>` element, autoplay, controls, loop.
- **⬇ Save** — triggers browser download of the video file as `.mp4`.
- **🗑 Delete** — removes from IndexedDB with confirmation dialog.
- **↗ Extend** — available only when video is not expired and `extensionCount < 20`. Navigates to the Extend tab and pre-populates the source video picker with this entry.
- **⚠ Expired** — badge shown if `createdAt` is older than 48 hours. Video may still be in IndexedDB (bytes stored locally) so playback still works, but the API will reject it for extension.

---

### Image Gallery

Accessible from within the generation tabs (via "Pick from Image Gallery" pickers) and as a standalone view. Uploaded images used as inputs are auto-saved here.

```
+----------------------------------------------------------------------+
|  Image Gallery                                [Upload Images]        |
+----------------------------------------------------------------------+
|  +--------+  +--------+  +--------+  +--------+  +--------+        |
|  | img    |  | img    |  | img    |  | img    |  | img    |        |
|  | thumb  |  | thumb  |  | thumb  |  | thumb  |  | thumb  |        |
|  |--------|  |--------|  |--------|  |--------|  |--------|        |
|  | name   |  | name   |  | name   |  | name   |  | name   |        |
|  | size   |  | size   |  | size   |  | size   |  | size   |        |
|  | date   |  | date   |  | date   |  | date   |  | date   |        |
|  | [🗑]   |  | [🗑]   |  | [🗑]   |  | [🗑]   |  | [🗑]   |        |
|  +--------+  +--------+  +--------+  +--------+  +--------+        |
+----------------------------------------------------------------------+
```

**ImageCard actions:**
- Click thumbnail — selects as input in whatever picker opened this gallery.
- **🗑 Delete** — removes from IndexedDB with confirmation.
- "Upload Images" button — opens file picker for bulk upload; each file is saved to IndexedDB.

---

### Settings Modal

Accessible via gear icon (⚙) in the top-right header at all times.

```
+------------------------------------------+
|  ⚙ Settings                          [×] |
+------------------------------------------+
|  Gemini API Key                           |
|  [••••••••••••••••••••] [Show] [Save]     |
|  ⓘ Stored in localStorage only.          |
|    For production, use a .env file.       |
|                                           |
|  Region                                   |
|  [Global (default) ▾]                     |
|  Options: Global | EU/UK/CH/MENA          |
|  ⓘ EU/UK/CH/MENA restricts person        |
|    generation to allow_adult only.        |
|                                           |
|  Storage Usage                            |
|  Videos: 12 items · ~240 MB              |
|  Images: 34 items · ~18 MB               |
|  [Clear All Videos] [Clear All Images]    |
|                                           |
|  [Close]                                  |
+------------------------------------------+
```

---

### Generation Status Area

Displayed below form controls on every generation tab during an active job.

```
+---------------------------------------------------------------------+
|  ● Submitting job…                                                  |
+---------------------------------------------------------------------+
|  ⏳ Generating… 43s elapsed  (typical: 11s – 6 min)                |
+---------------------------------------------------------------------+
|  ✅ Done — video saved to gallery                                   |
+---------------------------------------------------------------------+
|  ❌ Error: [message]                        [Retry] [Dismiss]       |
+---------------------------------------------------------------------+
```

States: `idle` (hidden), `submitting`, `polling` (with elapsed seconds ticker), `done`, `error`.

---

### User Flows

#### Primary: Text to Video
1. User opens app → Tab 1 active.
2. User types a prompt → character counter updates.
3. User selects aspect ratio, resolution, duration.
4. User clicks "Generate Video".
5. Status: submitting → polling (elapsed timer ticks).
6. On completion: status shows "Done". New VideoCard appears at top of Output Gallery.
7. User clicks ▶ Play → video modal opens, video plays.
8. User clicks ⬇ Save → browser downloads `.mp4`.

#### Secondary: Image to Video from Gallery
1. User has a prior image in ImageGallery (from a previous session or upload).
2. User opens Tab 2 → clicks "Pick from Image Gallery".
3. Mini modal shows all saved images as thumbnails.
4. User clicks a thumbnail → image pre-populated as starting frame.
5. User types prompt → clicks "Animate Image".
6. Job runs → result saved to VideoGallery.

#### Extend a Previous Video
1. User opens Tab 5.
2. Clicks source video picker → VideoGallery modal opens.
3. Selects a generated video → picker closes with video name shown.
4. Types extension prompt → clicks "Extend Video".
5. Result saved with `isExtension: true`. Extension count on source video incremented.

#### Gallery to Extend Shortcut
1. User is in any tab, sees a video card in Output Gallery.
2. Clicks "↗ Extend" on the card.
3. App switches to Tab 5 (Extend), pre-populates the source video with that card's video.

---

## Technical Implementation

### Stack

- **Runtime:** Node.js (local dev only, via Vite dev server)
- **Framework:** React 18 with TypeScript (strict mode)
- **Build tool:** Vite 5+
- **API SDK:** `@google/genai`
- **Storage:** IndexedDB via a thin custom wrapper (no external library)
- **Styling:** CSS Modules (one `.module.css` per component) — no external UI library

### Directory Structure

```
veo-tool/
├── .env                          # VITE_GEMINI_API_KEY=...
├── index.html
├── vite.config.ts
├── tsconfig.json
├── package.json
│
└── src/
    ├── main.tsx                  # React root mount
    ├── App.tsx                   # Tab router + Settings modal trigger
    ├── App.module.css
    │
    ├── types/
    │   ├── veo.ts                # All API-related TypeScript types
    │   └── db.ts                 # IndexedDB record types
    │
    ├── services/
    │   └── veoService.ts         # Only file that imports @google/genai
    │
    ├── db/
    │   ├── dbClient.ts           # IndexedDB open/upgrade logic
    │   ├── videoStore.ts         # CRUD for VideoRecord
    │   └── imageStore.ts         # CRUD for ImageRecord
    │
    ├── hooks/
    │   ├── useVideoGeneration.ts # Submit → poll → done lifecycle
    │   ├── useVideoGallery.ts    # Read/delete VideoRecords from IndexedDB
    │   └── useImageGallery.ts    # Read/delete ImageRecords from IndexedDB
    │
    ├── utils/
    │   ├── fileToBase64.ts       # File → base64 string
    │   ├── veoConfigBuilder.ts   # Typed config builder with constraint enforcement
    │   ├── regionConfig.ts       # personGeneration options by region
    │   └── videoAge.ts           # isExpired(createdAt: Date): boolean (> 48 hours)
    │
    ├── components/
    │   ├── layout/
    │   │   ├── TabBar.tsx        # Top tab navigation
    │   │   ├── TabBar.module.css
    │   │   ├── Header.tsx        # App title + settings gear
    │   │   └── Header.module.css
    │   │
    │   ├── shared/
    │   │   ├── ImageDropZone.tsx         # File drop + browse + gallery pick
    │   │   ├── ImageDropZone.module.css
    │   │   ├── GenerationStatusBar.tsx   # Idle/submitting/polling/done/error
    │   │   ├── GenerationStatusBar.module.css
    │   │   ├── VideoPlayerModal.tsx      # Full-screen video playback
    │   │   ├── VideoPlayerModal.module.css
    │   │   ├── ConfirmDialog.tsx         # Reusable confirmation dialog
    │   │   ├── ConfirmDialog.module.css
    │   │   ├── PromptControls.tsx        # Aspect/resolution/duration selects
    │   │   └── PromptControls.module.css
    │   │
    │   ├── gallery/
    │   │   ├── VideoGallery.tsx          # Grid of VideoCards
    │   │   ├── VideoGallery.module.css
    │   │   ├── VideoCard.tsx             # Individual video result card
    │   │   ├── VideoCard.module.css
    │   │   ├── ImageGallery.tsx          # Grid of ImageCards
    │   │   ├── ImageGallery.module.css
    │   │   ├── ImageCard.tsx             # Individual image card
    │   │   ├── ImageCard.module.css
    │   │   └── ImagePickerModal.tsx      # Mini gallery for input selection
    │   │
    │   └── settings/
    │       ├── SettingsModal.tsx
    │       └── SettingsModal.module.css
    │
    └── tabs/
        ├── TextToVideoTab.tsx
        ├── TextToVideoTab.module.css
        ├── ImageToVideoTab.tsx
        ├── ImageToVideoTab.module.css
        ├── RefImagesTab.tsx
        ├── RefImagesTab.module.css
        ├── InterpolateTab.tsx
        ├── InterpolateTab.module.css
        ├── ExtendTab.tsx
        ├── ExtendTab.module.css
        └── HelpTab.tsx
```

---

### Data Models

#### `VideoRecord` (IndexedDB store: `videos`)

```typescript
interface VideoRecord {
  id: string;                   // UUID v4
  createdAt: number;            // Date.now() timestamp
  prompt: string;               // Generation prompt
  negativePrompt?: string;      // Optional negative prompt
  mode: "text" | "image" | "reference" | "interpolate" | "extend";
  aspectRatio: "16:9" | "9:16";
  resolution: "720p" | "1080p" | "4k";
  durationSeconds: 4 | 6 | 8;
  videoBytes: Uint8Array;       // Raw MP4 bytes stored as Blob in IndexedDB
  mimeType: "video/mp4";
  isExtension: boolean;         // true if generated via video extension
  sourceVideoId?: string;       // id of the source video if isExtension=true
  extensionCount: number;       // how many times this video has been extended (max 20)
  operationName: string;        // Gemini API operation name for reference
}
```

**IndexedDB indexes on `videos` store:**
- `createdAt` (for sort by newest)
- `mode` (for filter by generation type)

#### `ImageRecord` (IndexedDB store: `images`)

```typescript
interface ImageRecord {
  id: string;                   // UUID v4
  createdAt: number;            // Date.now()
  name: string;                 // Original filename
  mimeType: string;             // "image/png" | "image/jpeg" | "image/webp"
  sizeBytes: number;            // Original file size in bytes
  imageBytes: Uint8Array;       // Raw image bytes stored as Blob
  base64: string;               // base64 string for API submission (cached on write)
}
```

---

### IndexedDB Schema

Database name: `veo-tool-db`
Version: `1`

```typescript
// src/db/dbClient.ts

const DB_NAME = "veo-tool-db";
const DB_VERSION = 1;

function openDB(): Promise<IDBDatabase> {
  return new Promise((resolve, reject) => {
    const request = indexedDB.open(DB_NAME, DB_VERSION);

    request.onupgradeneeded = (event) => {
      const db = (event.target as IDBOpenDBRequest).result;

      // Videos store
      const videoStore = db.createObjectStore("videos", { keyPath: "id" });
      videoStore.createIndex("createdAt", "createdAt");
      videoStore.createIndex("mode", "mode");

      // Images store
      const imageStore = db.createObjectStore("images", { keyPath: "id" });
      imageStore.createIndex("createdAt", "createdAt");
    };

    request.onsuccess = () => resolve(request.result);
    request.onerror = () => reject(request.error);
  });
}

export { openDB };
```

---

### Service Layer — `veoService.ts`

The only file that imports from `@google/genai`. All hooks call this service.

```typescript
// src/services/veoService.ts

import { GoogleGenAI } from "@google/genai";
import type { GenerateVideoOptions } from "../types/veo";

const MODEL = "veo-3.1-fast-generate-preview";

function getClient(): GoogleGenAI {
  // Prefer .env variable; fall back to localStorage (set via Settings modal)
  const apiKey =
    (import.meta.env.VITE_GEMINI_API_KEY as string | undefined) ||
    localStorage.getItem("veo_api_key") ||
    "";
  if (!apiKey) throw new Error("No Gemini API key configured. Open Settings to add your key.");
  return new GoogleGenAI({ apiKey });
}

export async function submitVideoGeneration(
  options: GenerateVideoOptions
): Promise<string> {
  const ai = getClient();

  const config: Record<string, unknown> = {};
  if (options.aspectRatio)      config.aspectRatio = options.aspectRatio;
  if (options.resolution)       config.resolution = options.resolution;
  if (options.durationSeconds)  config.durationSeconds = Number(options.durationSeconds);
  if (options.personGeneration) config.personGeneration = options.personGeneration;
  if (options.negativePrompt)   config.negativePrompt = options.negativePrompt;
  if (options.lastFrame)        config.lastFrame = options.lastFrame;

  if (options.referenceImages?.length) {
    config.referenceImages = options.referenceImages.map((ref) => ({
      image: { imageBytes: ref.imageBytes, mimeType: ref.mimeType },
      referenceType: "asset",
    }));
  }

  const payload: Record<string, unknown> = {
    model: MODEL,
    prompt: options.prompt,
    config,
  };

  if (options.startImage) payload.image = options.startImage;
  if (options.videoToExtend) payload.video = options.videoToExtend;

  const operation = await (ai.models.generateVideos as Function)(payload);
  if (!operation.name) throw new Error("API returned no operation name");
  return operation.name as string;
}

export interface PollResult {
  done: boolean;
  videoBytes?: Uint8Array;
  mimeType?: string;
  operationName: string;
}

export async function pollOperation(operationName: string): Promise<PollResult> {
  const ai = getClient();

  const operation = await ai.operations.getVideosOperation({
    operation: { name: operationName } as any,
  });

  if (!operation.done) return { done: false, operationName };

  const generated = operation.response?.generatedVideos?.[0];

  // Safety filter block — no video returned despite done=true
  if (!generated?.video) {
    throw new Error(
      "Generation was blocked by safety filters. You have not been charged. Please revise your prompt."
    );
  }

  let videoBytes: Uint8Array | undefined;

  if (generated.video.videoBytes) {
    videoBytes = new Uint8Array(
      typeof generated.video.videoBytes === "string"
        ? Uint8Array.from(atob(generated.video.videoBytes), (c) => c.charCodeAt(0))
        : generated.video.videoBytes
    );
  } else if (generated.video.uri) {
    // Download from URI using the API key
    const apiKey =
      (import.meta.env.VITE_GEMINI_API_KEY as string | undefined) ||
      localStorage.getItem("veo_api_key") ||
      "";
    const response = await fetch(`${generated.video.uri}&key=${apiKey}`);
    if (!response.ok) throw new Error(`Failed to download video: ${response.statusText}`);
    const buffer = await response.arrayBuffer();
    videoBytes = new Uint8Array(buffer);
  }

  if (!videoBytes) throw new Error("Could not retrieve video bytes from API response");

  return {
    done: true,
    videoBytes,
    mimeType: "video/mp4",
    operationName,
  };
}
```

---

### Custom Hook — `useVideoGeneration.ts`

```typescript
// src/hooks/useVideoGeneration.ts

import { useCallback, useRef, useState } from "react";
import { submitVideoGeneration, pollOperation } from "../services/veoService";
import { saveVideo } from "../db/videoStore";
import type { GenerateVideoOptions, GenerationState } from "../types/veo";

const POLL_INTERVAL_MS = 10_000;

const initialState: GenerationState = {
  status: "idle",
  operationName: null,
  error: null,
  elapsedSeconds: 0,
};

export function useVideoGeneration() {
  const [state, setState] = useState<GenerationState>(initialState);
  const tickerRef = useRef<ReturnType<typeof setInterval> | null>(null);
  const pollRef = useRef<ReturnType<typeof setTimeout> | null>(null);
  const startTimeRef = useRef<number>(0);
  const activeOptionsRef = useRef<GenerateVideoOptions | null>(null);

  const clearTimers = () => {
    if (tickerRef.current) clearInterval(tickerRef.current);
    if (pollRef.current) clearTimeout(pollRef.current);
  };

  const startTicker = () => {
    startTimeRef.current = Date.now();
    tickerRef.current = setInterval(() => {
      setState((p) => ({
        ...p,
        elapsedSeconds: Math.floor((Date.now() - startTimeRef.current) / 1000),
      }));
    }, 1000);
  };

  const poll = useCallback(
    (operationName: string, options: GenerateVideoOptions) => {
      pollRef.current = setTimeout(async () => {
        try {
          const result = await pollOperation(operationName);
          if (!result.done) {
            poll(operationName, options);
            return;
          }

          clearTimers();

          // Save to IndexedDB
          await saveVideo({
            prompt: options.prompt,
            negativePrompt: options.negativePrompt,
            mode: options.videoToExtend
              ? "extend"
              : options.referenceImages?.length
              ? "reference"
              : options.lastFrame
              ? "interpolate"
              : options.startImage
              ? "image"
              : "text",
            aspectRatio: options.aspectRatio ?? "16:9",
            resolution: options.resolution ?? "720p",
            durationSeconds: Number(options.durationSeconds ?? 8) as 4 | 6 | 8,
            videoBytes: result.videoBytes!,
            mimeType: "video/mp4",
            isExtension: !!options.videoToExtend,
            sourceVideoId: options.sourceVideoId,
            extensionCount: 0,
            operationName,
          });

          setState((p) => ({ ...p, status: "done" }));
        } catch (err) {
          clearTimers();
          setState((p) => ({
            ...p,
            status: "error",
            error: err instanceof Error ? err.message : "Unknown error",
          }));
        }
      }, POLL_INTERVAL_MS);
    },
    []
  );

  const generate = useCallback(
    async (options: GenerateVideoOptions) => {
      clearTimers();
      activeOptionsRef.current = options;
      setState({ ...initialState, status: "submitting" });

      try {
        const operationName = await submitVideoGeneration(options);
        setState((p) => ({ ...p, status: "polling", operationName }));
        startTicker();
        poll(operationName, options);
      } catch (err) {
        clearTimers();
        setState((p) => ({
          ...p,
          status: "error",
          error: err instanceof Error ? err.message : "Submission failed",
        }));
      }
    },
    [poll]
  );

  const retry = useCallback(() => {
    if (activeOptionsRef.current) generate(activeOptionsRef.current);
  }, [generate]);

  const reset = useCallback(() => {
    clearTimers();
    setState(initialState);
  }, []);

  return { state, generate, retry, reset };
}
```

---

### IndexedDB CRUD — `videoStore.ts`

```typescript
// src/db/videoStore.ts

import { openDB } from "./dbClient";
import type { VideoRecord } from "../types/db";
import { generateId } from "../utils/generateId";

export async function saveVideo(
  data: Omit<VideoRecord, "id" | "createdAt">
): Promise<VideoRecord> {
  const db = await openDB();
  const record: VideoRecord = { ...data, id: generateId(), createdAt: Date.now() };

  return new Promise((resolve, reject) => {
    const tx = db.transaction("videos", "readwrite");
    const req = tx.objectStore("videos").add(record);
    req.onsuccess = () => resolve(record);
    req.onerror = () => reject(req.error);
  });
}

export async function getAllVideos(): Promise<VideoRecord[]> {
  const db = await openDB();
  return new Promise((resolve, reject) => {
    const tx = db.transaction("videos", "readonly");
    const req = tx.objectStore("videos").index("createdAt").getAll();
    req.onsuccess = () => resolve((req.result as VideoRecord[]).reverse());
    req.onerror = () => reject(req.error);
  });
}

export async function getVideoById(id: string): Promise<VideoRecord | undefined> {
  const db = await openDB();
  return new Promise((resolve, reject) => {
    const tx = db.transaction("videos", "readonly");
    const req = tx.objectStore("videos").get(id);
    req.onsuccess = () => resolve(req.result as VideoRecord | undefined);
    req.onerror = () => reject(req.error);
  });
}

export async function deleteVideo(id: string): Promise<void> {
  const db = await openDB();
  return new Promise((resolve, reject) => {
    const tx = db.transaction("videos", "readwrite");
    const req = tx.objectStore("videos").delete(id);
    req.onsuccess = () => resolve();
    req.onerror = () => reject(req.error);
  });
}

export async function incrementExtensionCount(id: string): Promise<void> {
  const db = await openDB();
  return new Promise((resolve, reject) => {
    const tx = db.transaction("videos", "readwrite");
    const store = tx.objectStore("videos");
    const getReq = store.get(id);
    getReq.onsuccess = () => {
      const record = getReq.result as VideoRecord;
      record.extensionCount = (record.extensionCount ?? 0) + 1;
      const putReq = store.put(record);
      putReq.onsuccess = () => resolve();
      putReq.onerror = () => reject(putReq.error);
    };
    getReq.onerror = () => reject(getReq.error);
  });
}

export async function clearAllVideos(): Promise<void> {
  const db = await openDB();
  return new Promise((resolve, reject) => {
    const tx = db.transaction("videos", "readwrite");
    const req = tx.objectStore("videos").clear();
    req.onsuccess = () => resolve();
    req.onerror = () => reject(req.error);
  });
}
```

---

### IndexedDB CRUD — `imageStore.ts`

```typescript
// src/db/imageStore.ts

import { openDB } from "./dbClient";
import type { ImageRecord } from "../types/db";
import { generateId } from "../utils/generateId";

export async function saveImage(file: File): Promise<ImageRecord> {
  const db = await openDB();
  const arrayBuffer = await file.arrayBuffer();
  const imageBytes = new Uint8Array(arrayBuffer);
  const base64 = btoa(
    Array.from(imageBytes)
      .map((b) => String.fromCharCode(b))
      .join("")
  );

  const record: ImageRecord = {
    id: generateId(),
    createdAt: Date.now(),
    name: file.name,
    mimeType: file.type,
    sizeBytes: file.size,
    imageBytes,
    base64,
  };

  return new Promise((resolve, reject) => {
    const tx = db.transaction("images", "readwrite");
    const req = tx.objectStore("images").add(record);
    req.onsuccess = () => resolve(record);
    req.onerror = () => reject(req.error);
  });
}

export async function getAllImages(): Promise<ImageRecord[]> {
  const db = await openDB();
  return new Promise((resolve, reject) => {
    const tx = db.transaction("images", "readonly");
    const req = tx.objectStore("images").index("createdAt").getAll();
    req.onsuccess = () => resolve((req.result as ImageRecord[]).reverse());
    req.onerror = () => reject(req.error);
  });
}

export async function getImageById(id: string): Promise<ImageRecord | undefined> {
  const db = await openDB();
  return new Promise((resolve, reject) => {
    const tx = db.transaction("images", "readonly");
    const req = tx.objectStore("images").get(id);
    req.onsuccess = () => resolve(req.result as ImageRecord | undefined);
    req.onerror = () => reject(req.error);
  });
}

export async function deleteImage(id: string): Promise<void> {
  const db = await openDB();
  return new Promise((resolve, reject) => {
    const tx = db.transaction("images", "readwrite");
    const req = tx.objectStore("images").delete(id);
    req.onsuccess = () => resolve();
    req.onerror = () => reject(req.error);
  });
}

export async function clearAllImages(): Promise<void> {
  const db = await openDB();
  return new Promise((resolve, reject) => {
    const tx = db.transaction("images", "readwrite");
    const req = tx.objectStore("images").clear();
    req.onsuccess = () => resolve();
    req.onerror = () => reject(req.error);
  });
}
```

---

### `generateId` Utility

```typescript
// src/utils/generateId.ts

export function generateId(): string {
  return crypto.randomUUID();
}
```

---

### `fileToBase64` Utility

```typescript
// src/utils/fileToBase64.ts

export function fileToBase64(file: File): Promise<string> {
  return new Promise((resolve, reject) => {
    const reader = new FileReader();
    reader.onload = () => {
      const result = reader.result as string;
      resolve(result.split(",")[1] ?? "");
    };
    reader.onerror = () => reject(new Error("Failed to read file as base64"));
    reader.readAsDataURL(file);
  });
}
```

---

### `videoAge` Utility

```typescript
// src/utils/videoAge.ts

const TWO_DAYS_MS = 48 * 60 * 60 * 1000;

export function isExpired(createdAt: number): boolean {
  return Date.now() - createdAt > TWO_DAYS_MS;
}

export function ageLabel(createdAt: number): string {
  const diffMs = Date.now() - createdAt;
  const diffSec = Math.floor(diffMs / 1000);
  if (diffSec < 60) return `${diffSec}s ago`;
  const diffMin = Math.floor(diffSec / 60);
  if (diffMin < 60) return `${diffMin}min ago`;
  const diffHr = Math.floor(diffMin / 60);
  if (diffHr < 24) return `${diffHr}hr ago`;
  const diffDay = Math.floor(diffHr / 24);
  return `${diffDay}day ago`;
}
```

---

### `regionConfig` Utility

```typescript
// src/utils/regionConfig.ts

export type Region = "global" | "restricted";

export function getRegion(): Region {
  return (localStorage.getItem("veo_region") as Region | null) ?? "global";
}

export function setRegion(region: Region): void {
  localStorage.setItem("veo_region", region);
}

// In EU/UK/CH/MENA, text-to-video personGeneration is capped at allow_adult
export function getPersonGeneration(
  region: Region,
  hasImageInput: boolean
): "allow_all" | "allow_adult" {
  if (hasImageInput) return "allow_adult"; // API constraint regardless of region
  if (region === "restricted") return "allow_adult";
  return "allow_all";
}
```

---

### `veoConfigBuilder` Utility

```typescript
// src/utils/veoConfigBuilder.ts

import type { GenerateVideoOptions, AspectRatio, Resolution, DurationSeconds } from "../types/veo";

export class VeoConfigBuilder {
  private opts: Partial<GenerateVideoOptions> = {};

  prompt(text: string): this {
    if (text.length > 1024) throw new Error("Prompt exceeds 1024 character limit");
    this.opts.prompt = text;
    return this;
  }

  negative(text: string): this {
    this.opts.negativePrompt = text || undefined;
    return this;
  }

  aspect(ratio: AspectRatio): this {
    this.opts.aspectRatio = ratio;
    return this;
  }

  resolution(res: Resolution): this {
    if ((res === "1080p" || res === "4k") && this.opts.durationSeconds !== "8") {
      this.opts.durationSeconds = "8"; // auto-enforce
    }
    this.opts.resolution = res;
    return this;
  }

  duration(seconds: DurationSeconds): this {
    const res = this.opts.resolution;
    if ((res === "1080p" || res === "4k") && seconds !== "8") {
      throw new Error(`Resolution ${res} requires durationSeconds "8"`);
    }
    this.opts.durationSeconds = seconds;
    return this;
  }

  startImage(imageBytes: string, mimeType: string): this {
    this.opts.startImage = { imageBytes, mimeType };
    return this;
  }

  lastFrame(imageBytes: string, mimeType: string): this {
    this.opts.lastFrame = { imageBytes, mimeType };
    return this;
  }

  referenceImages(refs: Array<{ imageBytes: string; mimeType: string }>): this {
    if (refs.length > 3) throw new Error("Maximum 3 reference images allowed");
    this.opts.referenceImages = refs.map((r) => ({
      ...r,
      referenceType: "asset" as const,
    }));
    this.opts.durationSeconds = "8"; // auto-enforce
    return this;
  }

  videoExtension(videoBytes: string, mimeType: string, sourceVideoId?: string): this {
    this.opts.videoToExtend = { videoBytes, mimeType };
    this.opts.resolution = "720p"; // auto-enforce
    this.opts.durationSeconds = "8"; // auto-enforce
    this.opts.sourceVideoId = sourceVideoId;
    return this;
  }

  build(): GenerateVideoOptions {
    if (!this.opts.prompt && this.opts.prompt !== "") {
      throw new Error("Prompt is required");
    }
    return this.opts as GenerateVideoOptions;
  }
}
```

---

### Gallery Hooks

```typescript
// src/hooks/useVideoGallery.ts

import { useCallback, useEffect, useState } from "react";
import {
  getAllVideos,
  deleteVideo,
  clearAllVideos,
  incrementExtensionCount,
} from "../db/videoStore";
import type { VideoRecord } from "../types/db";

export function useVideoGallery() {
  const [videos, setVideos] = useState<VideoRecord[]>([]);
  const [loading, setLoading] = useState(true);

  const reload = useCallback(async () => {
    setLoading(true);
    const all = await getAllVideos();
    setVideos(all);
    setLoading(false);
  }, []);

  useEffect(() => { reload(); }, [reload]);

  const remove = useCallback(async (id: string) => {
    await deleteVideo(id);
    setVideos((prev) => prev.filter((v) => v.id !== id));
  }, []);

  const clearAll = useCallback(async () => {
    await clearAllVideos();
    setVideos([]);
  }, []);

  const bumpExtensionCount = useCallback(async (id: string) => {
    await incrementExtensionCount(id);
    await reload();
  }, [reload]);

  return { videos, loading, reload, remove, clearAll, bumpExtensionCount };
}
```

```typescript
// src/hooks/useImageGallery.ts

import { useCallback, useEffect, useState } from "react";
import { getAllImages, deleteImage, clearAllImages, saveImage } from "../db/imageStore";
import type { ImageRecord } from "../types/db";

export function useImageGallery() {
  const [images, setImages] = useState<ImageRecord[]>([]);
  const [loading, setLoading] = useState(true);

  const reload = useCallback(async () => {
    setLoading(true);
    const all = await getAllImages();
    setImages(all);
    setLoading(false);
  }, []);

  useEffect(() => { reload(); }, [reload]);

  const upload = useCallback(async (file: File): Promise<ImageRecord> => {
    const record = await saveImage(file);
    setImages((prev) => [record, ...prev]);
    return record;
  }, []);

  const remove = useCallback(async (id: string) => {
    await deleteImage(id);
    setImages((prev) => prev.filter((img) => img.id !== id));
  }, []);

  const clearAll = useCallback(async () => {
    await clearAllImages();
    setImages([]);
  }, []);

  return { images, loading, reload, upload, remove, clearAll };
}
```

---

### Core Components — Full Implementation

#### `App.tsx`

```tsx
// src/App.tsx

import { useState } from "react";
import { Header } from "./components/layout/Header";
import { TabBar } from "./components/layout/TabBar";
import { SettingsModal } from "./components/settings/SettingsModal";
import { TextToVideoTab } from "./tabs/TextToVideoTab";
import { ImageToVideoTab } from "./tabs/ImageToVideoTab";
import { RefImagesTab } from "./tabs/RefImagesTab";
import { InterpolateTab } from "./tabs/InterpolateTab";
import { ExtendTab } from "./tabs/ExtendTab";
import { HelpTab } from "./tabs/HelpTab";
import styles from "./App.module.css";

export type TabId =
  | "text-to-video"
  | "img-to-video"
  | "ref-images"
  | "interpolate"
  | "extend"
  | "help";

// Shared context: when user clicks "↗ Extend" on a VideoCard,
// the app switches to Extend tab and pre-populates sourceVideoId.
interface ExtendContext {
  sourceVideoId: string;
  trigger: number; // increment to force effect re-run
}

export default function App() {
  const [activeTab, setActiveTab] = useState<TabId>("text-to-video");
  const [settingsOpen, setSettingsOpen] = useState(false);
  const [extendContext, setExtendContext] = useState<ExtendContext | null>(null);

  const handleExtendFromGallery = (sourceVideoId: string) => {
    setExtendContext({ sourceVideoId, trigger: Date.now() });
    setActiveTab("extend");
  };

  return (
    <div className={styles.appShell}>
      <Header onSettingsClick={() => setSettingsOpen(true)} />
      <TabBar activeTab={activeTab} onTabChange={setActiveTab} />

      <main className={styles.tabContent}>
        {activeTab === "text-to-video" && (
          <TextToVideoTab onExtendRequest={handleExtendFromGallery} />
        )}
        {activeTab === "img-to-video" && (
          <ImageToVideoTab onExtendRequest={handleExtendFromGallery} />
        )}
        {activeTab === "ref-images" && (
          <RefImagesTab onExtendRequest={handleExtendFromGallery} />
        )}
        {activeTab === "interpolate" && (
          <InterpolateTab onExtendRequest={handleExtendFromGallery} />
        )}
        {activeTab === "extend" && (
          <ExtendTab extendContext={extendContext} />
        )}
        {activeTab === "help" && <HelpTab />}
      </main>

      {settingsOpen && (
        <SettingsModal onClose={() => setSettingsOpen(false)} />
      )}
    </div>
  );
}
```

---

#### `TabBar.tsx`

```tsx
// src/components/layout/TabBar.tsx

import type { TabId } from "../../App";
import styles from "./TabBar.module.css";

interface Props {
  activeTab: TabId;
  onTabChange: (tab: TabId) => void;
}

const TABS: { id: TabId; label: string }[] = [
  { id: "text-to-video", label: "Text → Video" },
  { id: "img-to-video", label: "Img → Video" },
  { id: "ref-images", label: "Ref Images" },
  { id: "interpolate", label: "Interpolate" },
  { id: "extend", label: "Extend" },
  { id: "help", label: "Help" },
];

export function TabBar({ activeTab, onTabChange }: Props) {
  return (
    <nav className={styles.tabBar} role="tablist">
      {TABS.map((tab) => (
        <button
          key={tab.id}
          role="tab"
          aria-selected={activeTab === tab.id}
          className={`${styles.tab} ${activeTab === tab.id ? styles.active : ""}`}
          onClick={() => onTabChange(tab.id)}
        >
          {tab.label}
        </button>
      ))}
    </nav>
  );
}
```

---

#### `GenerationStatusBar.tsx`

```tsx
// src/components/shared/GenerationStatusBar.tsx

import type { GenerationState } from "../../types/veo";
import styles from "./GenerationStatusBar.module.css";

interface Props {
  state: GenerationState;
  onRetry?: () => void;
  onDismiss?: () => void;
}

export function GenerationStatusBar({ state, onRetry, onDismiss }: Props) {
  if (state.status === "idle") return null;

  return (
    <div
      className={`${styles.statusBar} ${styles[state.status]}`}
      role="status"
      aria-live="polite"
    >
      {state.status === "submitting" && (
        <span>● Submitting job…</span>
      )}

      {state.status === "polling" && (
        <span>
          ⏳ Generating… {state.elapsedSeconds}s elapsed
          <small> (typical: 11s – 6 min)</small>
        </span>
      )}

      {state.status === "done" && (
        <span>✅ Done — video saved to gallery</span>
      )}

      {state.status === "error" && (
        <span className={styles.errorRow}>
          <span role="alert">❌ {state.error}</span>
          {onRetry && (
            <button className={styles.retryBtn} onClick={onRetry}>
              Retry
            </button>
          )}
          {onDismiss && (
            <button className={styles.dismissBtn} onClick={onDismiss}>
              Dismiss
            </button>
          )}
        </span>
      )}
    </div>
  );
}
```

---

#### `PromptControls.tsx`

```tsx
// src/components/shared/PromptControls.tsx

import type { AspectRatio, Resolution, DurationSeconds } from "../../types/veo";
import styles from "./PromptControls.module.css";

interface Props {
  aspectRatio: AspectRatio;
  resolution: Resolution;
  durationSeconds: DurationSeconds;
  onAspectRatioChange: (v: AspectRatio) => void;
  onResolutionChange: (v: Resolution) => void;
  onDurationChange: (v: DurationSeconds) => void;
  // When true, duration is locked to 8s and shown as static text
  lockDuration?: boolean;
  // When true, resolution is locked to 720p
  lockResolution?: boolean;
}

export function PromptControls({
  aspectRatio,
  resolution,
  durationSeconds,
  onAspectRatioChange,
  onResolutionChange,
  onDurationChange,
  lockDuration = false,
  lockResolution = false,
}: Props) {
  const highRes = resolution === "1080p" || resolution === "4k";

  const handleResolutionChange = (v: Resolution) => {
    onResolutionChange(v);
    if (v === "1080p" || v === "4k") {
      onDurationChange("8"); // auto-enforce
    }
  };

  return (
    <div className={styles.controls}>
      <label className={styles.field}>
        <span>Aspect Ratio</span>
        <select
          value={aspectRatio}
          onChange={(e) => onAspectRatioChange(e.target.value as AspectRatio)}
        >
          <option value="16:9">Landscape (16:9)</option>
          <option value="9:16">Portrait (9:16)</option>
        </select>
      </label>

      <label className={styles.field}>
        <span>Resolution</span>
        {lockResolution ? (
          <span className={styles.lockedLabel}>720p</span>
        ) : (
          <select
            value={resolution}
            onChange={(e) => handleResolutionChange(e.target.value as Resolution)}
          >
            <option value="720p">720p</option>
            <option value="1080p">1080p (8s only)</option>
            <option value="4k">4K (8s only)</option>
          </select>
        )}
      </label>

      <label className={styles.field}>
        <span>Duration</span>
        {lockDuration || highRes ? (
          <span className={styles.lockedLabel}>
            8s{highRes ? " (required for this resolution)" : " (required)"}
          </span>
        ) : (
          <select
            value={durationSeconds}
            onChange={(e) => onDurationChange(e.target.value as DurationSeconds)}
          >
            <option value="4">4 seconds</option>
            <option value="6">6 seconds</option>
            <option value="8">8 seconds</option>
          </select>
        )}
      </label>
    </div>
  );
}
```

---

#### `ImageDropZone.tsx`

```tsx
// src/components/shared/ImageDropZone.tsx

import { useRef, useState } from "react";
import { saveImage } from "../../db/imageStore";
import type { ImageRecord } from "../../types/db";
import styles from "./ImageDropZone.module.css";

interface Props {
  label: string;
  value: ImageRecord | null;
  onSelect: (record: ImageRecord) => void;
  onClear: () => void;
  onPickFromGallery: () => void;
}

export function ImageDropZone({ label, value, onSelect, onClear, onPickFromGallery }: Props) {
  const inputRef = useRef<HTMLInputElement>(null);
  const [dragging, setDragging] = useState(false);

  const handleFile = async (file: File) => {
    if (!file.type.startsWith("image/")) return;
    if (file.size > 20 * 1024 * 1024) {
      alert("Image must be under 20 MB");
      return;
    }
    const record = await saveImage(file);
    onSelect(record);
  };

  const handleDrop = (e: React.DragEvent) => {
    e.preventDefault();
    setDragging(false);
    const file = e.dataTransfer.files[0];
    if (file) handleFile(file);
  };

  const previewSrc = value
    ? URL.createObjectURL(new Blob([value.imageBytes], { type: value.mimeType }))
    : null;

  return (
    <div className={styles.wrapper}>
      <span className={styles.label}>{label}</span>

      {value ? (
        <div className={styles.preview}>
          <img src={previewSrc!} alt={value.name} className={styles.thumb} />
          <button className={styles.clearBtn} onClick={onClear} title="Clear">
            ×
          </button>
          <span className={styles.imageName}>{value.name}</span>
        </div>
      ) : (
        <div
          className={`${styles.dropZone} ${dragging ? styles.dragging : ""}`}
          onDragOver={(e) => { e.preventDefault(); setDragging(true); }}
          onDragLeave={() => setDragging(false)}
          onDrop={handleDrop}
          onClick={() => inputRef.current?.click()}
          role="button"
          tabIndex={0}
          aria-label={`Upload ${label}`}
        >
          <span>Drop image here or click to browse</span>
          <input
            ref={inputRef}
            type="file"
            accept="image/png,image/jpeg,image/webp"
            style={{ display: "none" }}
            onChange={(e) => {
              const file = e.target.files?.[0];
              if (file) handleFile(file);
            }}
          />
        </div>
      )}

      <button className={styles.galleryBtn} onClick={onPickFromGallery}>
        Pick from Image Gallery
      </button>
    </div>
  );
}
```

---

#### `VideoCard.tsx`

```tsx
// src/components/gallery/VideoCard.tsx

import { useState } from "react";
import type { VideoRecord } from "../../types/db";
import { isExpired, ageLabel } from "../../utils/videoAge";
import { VideoPlayerModal } from "../shared/VideoPlayerModal";
import { ConfirmDialog } from "../shared/ConfirmDialog";
import styles from "./VideoCard.module.css";

interface Props {
  video: VideoRecord;
  onDelete: (id: string) => void;
  onExtend: (id: string) => void;
}

export function VideoCard({ video, onDelete, onExtend }: Props) {
  const [playing, setPlaying] = useState(false);
  const [confirmDelete, setConfirmDelete] = useState(false);
  const expired = isExpired(video.createdAt);
  const maxExtensions = (video.extensionCount ?? 0) >= 20;

  const videoObjectUrl = URL.createObjectURL(
    new Blob([video.videoBytes], { type: video.mimeType })
  );

  const handleSave = () => {
    const a = document.createElement("a");
    a.href = videoObjectUrl;
    a.download = `veo-${video.id}.mp4`;
    a.click();
  };

  return (
    <div className={styles.card}>
      {/* Thumbnail — video poster frame */}
      <div className={styles.thumb} onClick={() => setPlaying(true)} role="button">
        <video
          src={videoObjectUrl}
          className={styles.thumbVideo}
          muted
          preload="metadata"
        />
        <span className={styles.playOverlay}>▶</span>
        {expired && (
          <span className={styles.expiredBadge} title="Older than 48h — cannot extend">
            ⚠ Expired
          </span>
        )}
      </div>

      <div className={styles.meta}>
        <p className={styles.prompt} title={video.prompt}>
          {video.prompt.length > 80 ? video.prompt.slice(0, 80) + "…" : video.prompt}
        </p>
        <p className={styles.specs}>
          {video.resolution} · {video.durationSeconds}s · {video.aspectRatio}
        </p>
        <p className={styles.age}>{ageLabel(video.createdAt)}</p>
        {video.isExtension && (
          <span className={styles.extensionBadge}>↗ Extension</span>
        )}
      </div>

      <div className={styles.actions}>
        <button onClick={() => setPlaying(true)} title="Play">▶ Play</button>
        <button onClick={handleSave} title="Save to disk">⬇ Save</button>
        <button onClick={() => setConfirmDelete(true)} title="Delete" className={styles.deleteBtn}>
          🗑
        </button>
        {!expired && !maxExtensions && (
          <button onClick={() => onExtend(video.id)} title="Extend this video">
            ↗ Extend
          </button>
        )}
        {maxExtensions && (
          <span className={styles.maxExt} title="Maximum 20 extensions reached">
            Max ext.
          </span>
        )}
      </div>

      {playing && (
        <VideoPlayerModal
          src={videoObjectUrl}
          onClose={() => setPlaying(false)}
        />
      )}

      {confirmDelete && (
        <ConfirmDialog
          message="Delete this video? This cannot be undone."
          onConfirm={() => { onDelete(video.id); setConfirmDelete(false); }}
          onCancel={() => setConfirmDelete(false)}
        />
      )}
    </div>
  );
}
```

---

#### `VideoGallery.tsx`

```tsx
// src/components/gallery/VideoGallery.tsx

import { useVideoGallery } from "../../hooks/useVideoGallery";
import { VideoCard } from "./VideoCard";
import styles from "./VideoGallery.module.css";

interface Props {
  onExtendRequest: (videoId: string) => void;
  // If provided, only show videos newer than this ISO timestamp (for per-tab recent results)
  showAll?: boolean;
}

export function VideoGallery({ onExtendRequest, showAll = true }: Props) {
  const { videos, loading, remove } = useVideoGallery();

  if (loading) return <p className={styles.loading}>Loading gallery…</p>;
  if (videos.length === 0) return <p className={styles.empty}>No videos yet. Generate one above.</p>;

  return (
    <section className={styles.gallery}>
      <h2 className={styles.heading}>Output Gallery</h2>
      <div className={styles.grid}>
        {videos.map((v) => (
          <VideoCard
            key={v.id}
            video={v}
            onDelete={remove}
            onExtend={onExtendRequest}
          />
        ))}
      </div>
    </section>
  );
}
```

---

#### `ImagePickerModal.tsx`

```tsx
// src/components/gallery/ImagePickerModal.tsx

import { useImageGallery } from "../../hooks/useImageGallery";
import type { ImageRecord } from "../../types/db";
import styles from "./ImagePickerModal.module.css";

interface Props {
  onSelect: (record: ImageRecord) => void;
  onClose: () => void;
}

export function ImagePickerModal({ onSelect, onClose }: Props) {
  const { images, loading } = useImageGallery();

  return (
    <div className={styles.overlay} onClick={onClose} role="dialog" aria-modal="true">
      <div className={styles.modal} onClick={(e) => e.stopPropagation()}>
        <div className={styles.header}>
          <h3>Pick from Image Gallery</h3>
          <button onClick={onClose}>×</button>
        </div>

        {loading && <p>Loading…</p>}

        {!loading && images.length === 0 && (
          <p className={styles.empty}>No images saved yet. Upload an image to get started.</p>
        )}

        <div className={styles.grid}>
          {images.map((img) => {
            const src = URL.createObjectURL(
              new Blob([img.imageBytes], { type: img.mimeType })
            );
            return (
              <button
                key={img.id}
                className={styles.imageThumb}
                onClick={() => { onSelect(img); onClose(); }}
                title={img.name}
              >
                <img src={src} alt={img.name} />
                <span>{img.name}</span>
              </button>
            );
          })}
        </div>
      </div>
    </div>
  );
}
```

---

### Tab Implementations

#### `TextToVideoTab.tsx`

```tsx
// src/tabs/TextToVideoTab.tsx

import { useState } from "react";
import { useVideoGeneration } from "../hooks/useVideoGeneration";
import { useRegion } from "../hooks/useRegion";
import { PromptControls } from "../components/shared/PromptControls";
import { GenerationStatusBar } from "../components/shared/GenerationStatusBar";
import { VideoGallery } from "../components/gallery/VideoGallery";
import { VeoConfigBuilder } from "../utils/veoConfigBuilder";
import { getPersonGeneration } from "../utils/regionConfig";
import type { AspectRatio, Resolution, DurationSeconds } from "../types/veo";
import styles from "./TextToVideoTab.module.css";

interface Props {
  onExtendRequest: (videoId: string) => void;
}

export function TextToVideoTab({ onExtendRequest }: Props) {
  const [prompt, setPrompt] = useState("");
  const [negativePrompt, setNegativePrompt] = useState("");
  const [aspectRatio, setAspectRatio] = useState<AspectRatio>("16:9");
  const [resolution, setResolution] = useState<Resolution>("720p");
  const [duration, setDuration] = useState<DurationSeconds>("8");
  const { state, generate, retry, reset } = useVideoGeneration();
  const region = useRegion();

  const isLoading = state.status === "submitting" || state.status === "polling";

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    if (!prompt.trim()) return;

    const options = new VeoConfigBuilder()
      .prompt(prompt.trim())
      .negative(negativePrompt.trim())
      .aspect(aspectRatio)
      .resolution(resolution)
      .duration(duration)
      .build();

    options.personGeneration = getPersonGeneration(region, false);
    generate(options);
  };

  return (
    <div className={styles.tab}>
      <form onSubmit={handleSubmit} className={styles.form}>
        <label className={styles.field}>
          <span>Prompt <small>{prompt.length}/1024</small></span>
          <textarea
            value={prompt}
            onChange={(e) => setPrompt(e.target.value.slice(0, 1024))}
            placeholder="Describe your video in detail: subject, action, style, camera motion, ambiance…"
            rows={5}
            required
          />
        </label>

        <label className={styles.field}>
          <span>Negative Prompt <small>(optional)</small></span>
          <input
            type="text"
            value={negativePrompt}
            onChange={(e) => setNegativePrompt(e.target.value)}
            placeholder="Elements to exclude — no negation words (e.g. 'walls, dark atmosphere')"
          />
        </label>

        <PromptControls
          aspectRatio={aspectRatio}
          resolution={resolution}
          durationSeconds={duration}
          onAspectRatioChange={setAspectRatio}
          onResolutionChange={setResolution}
          onDurationChange={setDuration}
        />

        <button type="submit" disabled={isLoading || !prompt.trim()} className={styles.submitBtn}>
          {isLoading ? "Generating…" : "Generate Video"}
        </button>
      </form>

      <GenerationStatusBar state={state} onRetry={retry} onDismiss={reset} />
      <VideoGallery onExtendRequest={onExtendRequest} />
    </div>
  );
}
```

---

#### `ExtendTab.tsx`

```tsx
// src/tabs/ExtendTab.tsx

import { useEffect, useState } from "react";
import { useVideoGeneration } from "../hooks/useVideoGeneration";
import { useVideoGallery } from "../hooks/useVideoGallery";
import { GenerationStatusBar } from "../components/shared/GenerationStatusBar";
import { VideoGallery } from "../components/gallery/VideoGallery";
import { VeoConfigBuilder } from "../utils/veoConfigBuilder";
import { isExpired } from "../utils/videoAge";
import type { VideoRecord } from "../types/db";
import styles from "./ExtendTab.module.css";

interface ExtendContext {
  sourceVideoId: string;
  trigger: number;
}

interface Props {
  extendContext: ExtendContext | null;
  onExtendRequest: (videoId: string) => void;
}

export function ExtendTab({ extendContext, onExtendRequest }: Props) {
  const [prompt, setPrompt] = useState("");
  const [selectedVideo, setSelectedVideo] = useState<VideoRecord | null>(null);
  const [pickerOpen, setPickerOpen] = useState(false);
  const { state, generate, retry, reset } = useVideoGeneration();
  const { videos, bumpExtensionCount } = useVideoGallery();

  const isLoading = state.status === "submitting" || state.status === "polling";

  // Pre-populate from "↗ Extend" shortcut in gallery
  useEffect(() => {
    if (!extendContext) return;
    const found = videos.find((v) => v.id === extendContext.sourceVideoId);
    if (found) setSelectedVideo(found);
  }, [extendContext?.trigger]);

  // Eligible source videos: not expired, extensionCount < 20
  const eligibleVideos = videos.filter(
    (v) => !isExpired(v.createdAt) && (v.extensionCount ?? 0) < 20
  );

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!selectedVideo || !prompt.trim()) return;

    const videoBase64 = btoa(
      Array.from(selectedVideo.videoBytes)
        .map((b) => String.fromCharCode(b))
        .join("")
    );

    const options = new VeoConfigBuilder()
      .prompt(prompt.trim())
      .videoExtension(videoBase64, "video/mp4", selectedVideo.id)
      .build();

    generate(options);
  };

  // On done: increment extension count on source video
  useEffect(() => {
    if (state.status === "done" && selectedVideo) {
      bumpExtensionCount(selectedVideo.id);
    }
  }, [state.status]);

  return (
    <div className={styles.tab}>
      <form onSubmit={handleSubmit} className={styles.form}>
        <div className={styles.field}>
          <span>Source Video</span>
          <div className={styles.videoPicker}>
            {selectedVideo ? (
              <div className={styles.selectedVideo}>
                <span>{selectedVideo.prompt.slice(0, 60)}…</span>
                <span className={styles.meta}>
                  {selectedVideo.resolution} · {selectedVideo.durationSeconds}s
                </span>
                <button type="button" onClick={() => setSelectedVideo(null)}>
                  Change
                </button>
              </div>
            ) : (
              <button type="button" onClick={() => setPickerOpen(true)}>
                Pick Source Video from Gallery ▾
              </button>
            )}
          </div>
        </div>

        <label className={styles.field}>
          <span>Extension Prompt <small>{prompt.length}/1024</small></span>
          <textarea
            value={prompt}
            onChange={(e) => setPrompt(e.target.value.slice(0, 1024))}
            placeholder="Describe how to continue the video…"
            rows={4}
            required
          />
        </label>

        <div className={styles.lockedParams}>
          <span>Resolution: <strong>720p</strong></span>
          <span>Duration: <strong>8s</strong></span>
          <small>(Required for video extension)</small>
        </div>

        <button
          type="submit"
          disabled={isLoading || !selectedVideo || !prompt.trim()}
          className={styles.submitBtn}
        >
          {isLoading ? "Extending…" : "Extend Video"}
        </button>
      </form>

      <GenerationStatusBar state={state} onRetry={retry} onDismiss={reset} />

      {/* Video picker modal */}
      {pickerOpen && (
        <div className={styles.pickerOverlay} onClick={() => setPickerOpen(false)}>
          <div className={styles.pickerModal} onClick={(e) => e.stopPropagation()}>
            <div className={styles.pickerHeader}>
              <h3>Select Source Video</h3>
              <button onClick={() => setPickerOpen(false)}>×</button>
            </div>
            {eligibleVideos.length === 0 ? (
              <p>No eligible videos. Generate a video first, or check that existing videos are not expired or at max extensions.</p>
            ) : (
              <div className={styles.pickerGrid}>
                {eligibleVideos.map((v) => {
                  const src = URL.createObjectURL(
                    new Blob([v.videoBytes], { type: v.mimeType })
                  );
                  return (
                    <button
                      key={v.id}
                      className={styles.pickerCard}
                      onClick={() => { setSelectedVideo(v); setPickerOpen(false); }}
                    >
                      <video src={src} muted preload="metadata" className={styles.pickerThumb} />
                      <span>{v.prompt.slice(0, 50)}…</span>
                      <small>{v.resolution} · ext ×{v.extensionCount ?? 0}</small>
                    </button>
                  );
                })}
              </div>
            )}
          </div>
        </div>
      )}

      <VideoGallery onExtendRequest={onExtendRequest} />
    </div>
  );
}
```

---

### Additional Hooks

#### `useRegion.ts`

```typescript
// src/hooks/useRegion.ts

import { useEffect, useState } from "react";
import { getRegion, type Region } from "../utils/regionConfig";

export function useRegion(): Region {
  const [region, setRegion] = useState<Region>(getRegion());

  useEffect(() => {
    // Re-read from localStorage in case Settings modal updated it
    const handler = () => setRegion(getRegion());
    window.addEventListener("storage", handler);
    return () => window.removeEventListener("storage", handler);
  }, []);

  return region;
}
```

---

### `SettingsModal.tsx`

```tsx
// src/components/settings/SettingsModal.tsx

import { useState } from "react";
import { getRegion, setRegion, type Region } from "../../utils/regionConfig";
import { clearAllVideos } from "../../db/videoStore";
import { clearAllImages } from "../../db/imageStore";
import styles from "./SettingsModal.module.css";

interface Props {
  onClose: () => void;
}

export function SettingsModal({ onClose }: Props) {
  const [apiKey, setApiKey] = useState(localStorage.getItem("veo_api_key") ?? "");
  const [showKey, setShowKey] = useState(false);
  const [region, setRegionState] = useState<Region>(getRegion());
  const [saved, setSaved] = useState(false);

  const saveKey = () => {
    localStorage.setItem("veo_api_key", apiKey.trim());
    setSaved(true);
    setTimeout(() => setSaved(false), 2000);
  };

  const handleRegionChange = (r: Region) => {
    setRegionState(r);
    setRegion(r);
    window.dispatchEvent(new Event("storage")); // notify useRegion hook
  };

  const handleClearVideos = async () => {
    if (!confirm("Delete all saved videos? This cannot be undone.")) return;
    await clearAllVideos();
  };

  const handleClearImages = async () => {
    if (!confirm("Delete all saved images? This cannot be undone.")) return;
    await clearAllImages();
  };

  return (
    <div className={styles.overlay} onClick={onClose} role="dialog" aria-modal="true">
      <div className={styles.modal} onClick={(e) => e.stopPropagation()}>
        <div className={styles.header}>
          <h2>⚙ Settings</h2>
          <button onClick={onClose} aria-label="Close settings">×</button>
        </div>

        <section className={styles.section}>
          <h3>Gemini API Key</h3>
          <p className={styles.note}>
            Overrides <code>VITE_GEMINI_API_KEY</code> from .env. Stored in
            localStorage only — never leave an API key in a production bundle.
          </p>
          <div className={styles.keyRow}>
            <input
              type={showKey ? "text" : "password"}
              value={apiKey}
              onChange={(e) => setApiKey(e.target.value)}
              placeholder="AIza…"
            />
            <button type="button" onClick={() => setShowKey((p) => !p)}>
              {showKey ? "Hide" : "Show"}
            </button>
            <button type="button" onClick={saveKey}>
              {saved ? "Saved ✓" : "Save"}
            </button>
          </div>
        </section>

        <section className={styles.section}>
          <h3>Region</h3>
          <select
            value={region}
            onChange={(e) => handleRegionChange(e.target.value as Region)}
          >
            <option value="global">Global (default)</option>
            <option value="restricted">EU / UK / CH / MENA</option>
          </select>
          <p className={styles.note}>
            EU/UK/CH/MENA restricts person generation to <code>allow_adult</code> only.
          </p>
        </section>

        <section className={styles.section}>
          <h3>Storage</h3>
          <div className={styles.storageActions}>
            <button className={styles.dangerBtn} onClick={handleClearVideos}>
              Clear All Videos
            </button>
            <button className={styles.dangerBtn} onClick={handleClearImages}>
              Clear All Images
            </button>
          </div>
        </section>

        <button className={styles.closeBtn} onClick={onClose}>Close</button>
      </div>
    </div>
  );
}
```

---

### `HelpTab.tsx` — Inline Reference

```tsx
// src/tabs/HelpTab.tsx

import { useState } from "react";
import styles from "./HelpTab.module.css";

type HelpSection = "overview" | "prompt-guide" | "audio-guide" | "parameters" | "tips";

export function HelpTab() {
  const [section, setSection] = useState<HelpSection>("overview");

  return (
    <div className={styles.tab}>
      <nav className={styles.subTabs}>
        {(["overview", "prompt-guide", "audio-guide", "parameters", "tips"] as HelpSection[]).map(
          (s) => (
            <button
              key={s}
              className={`${styles.subTab} ${section === s ? styles.active : ""}`}
              onClick={() => setSection(s)}
            >
              {s === "overview" && "Model Overview"}
              {s === "prompt-guide" && "Prompt Guide"}
              {s === "audio-guide" && "Audio Guide"}
              {s === "parameters" && "Parameters"}
              {s === "tips" && "Tips & Limits"}
            </button>
          )
        )}
      </nav>

      <div className={styles.content}>
        {section === "overview" && <ModelOverview />}
        {section === "prompt-guide" && <PromptGuide />}
        {section === "audio-guide" && <AudioGuide />}
        {section === "parameters" && <ParametersReference />}
        {section === "tips" && <TipsAndLimits />}
      </div>
    </div>
  );
}

function ModelOverview() {
  return (
    <article>
      <h2>Veo 3.1 Fast — Model Overview</h2>
      <p>
        <strong>Model code:</strong> <code>veo-3.1-fast-generate-preview</code>
        <br />
        Speed-optimised variant of Google's Veo 3.1. Ideal for rapid iteration,
        ad generation pipelines, and social media content tools.
      </p>
      <table>
        <thead><tr><th>Property</th><th>Value</th></tr></thead>
        <tbody>
          <tr><td>Input</td><td>Text, Image</td></tr>
          <tr><td>Output</td><td>Video with native audio</td></tr>
          <tr><td>Max prompt</td><td>1,024 tokens</td></tr>
          <tr><td>Resolutions</td><td>720p (default), 1080p, 4K</td></tr>
          <tr><td>Frame rate</td><td>24 fps</td></tr>
          <tr><td>Duration</td><td>4s, 6s, 8s</td></tr>
          <tr><td>Aspect ratios</td><td>16:9 (default), 9:16</td></tr>
          <tr><td>Videos per request</td><td>1</td></tr>
        </tbody>
      </table>
      <h3>Veo 3.1 Fast Exclusive Features</h3>
      <ul>
        <li>Native audio — sound effects, ambient noise, dialogue</li>
        <li>Portrait output (9:16)</li>
        <li>Video extension — extend a previous Veo video by 7s, up to 20×</li>
        <li>Frame interpolation — specify first and/or last frame</li>
        <li>Reference images — up to 3 asset images for subject consistency</li>
      </ul>
    </article>
  );
}

function PromptGuide() {
  return (
    <article>
      <h2>Prompt Writing Guide</h2>
      <p>Include as many of these elements as are relevant to your scene:</p>
      <table>
        <thead><tr><th>Element</th><th>Description</th><th>Example</th></tr></thead>
        <tbody>
          <tr><td>Subject</td><td>Main focus</td><td>a calico kitten</td></tr>
          <tr><td>Action</td><td>What it's doing</td><td>sleeping in a patch of sunlight</td></tr>
          <tr><td>Style</td><td>Visual/cinematic genre</td><td>cinematic, 35mm film grain</td></tr>
          <tr><td>Camera motion</td><td>How camera moves</td><td>slow panning wide shot</td></tr>
          <tr><td>Composition</td><td>Shot framing</td><td>medium close-up, shallow depth of field</td></tr>
          <tr><td>Focus / lens</td><td>Optical effects</td><td>soft focus background, macro lens</td></tr>
          <tr><td>Ambiance</td><td>Colour and light mood</td><td>warm golden hour tones</td></tr>
        </tbody>
      </table>
      <h3>Negative Prompts</h3>
      <p>
        ❌ <strong>Wrong:</strong> <em>"no walls, don't show people"</em>
        <br />
        ✅ <strong>Correct:</strong> <em>"walls, frames, people, urban background"</em>
        <br />
        Do not use negation words. Describe what you don't want as plain nouns.
      </p>
      <h3>Simple vs Detailed</h3>
      <p>
        More descriptive prompts produce better results. For critical shots, add
        full cinematic description including camera motion, lighting, and mood.
      </p>
    </article>
  );
}

function AudioGuide() {
  return (
    <article>
      <h2>Prompting for Audio</h2>
      <p>Veo 3.1 generates audio natively — cue it directly in your prompt text.</p>
      <h3>Dialogue</h3>
      <p>Use quotes for specific speech:</p>
      <blockquote>A man murmurs, 'This must be it. That's the secret code.'</blockquote>
      <h3>Sound Effects</h3>
      <p>Describe sounds explicitly:</p>
      <blockquote>Tires screeching loudly on wet asphalt, engine roaring.</blockquote>
      <h3>Ambient Noise</h3>
      <p>Describe the environment's soundscape:</p>
      <blockquote>A faint, eerie hum resonates in the background, distant wind.</blockquote>
      <h3>Audio Safety Filter</h3>
      <p>
        Veo 3.1 may block a generation due to audio safety issues. If blocked,
        you are <strong>not charged</strong>. Revise your prompt if this occurs.
        Voice in extensions only carries if present in the final second of the
        source video.
      </p>
    </article>
  );
}

function ParametersReference() {
  return (
    <article>
      <h2>API Parameters</h2>
      <table>
        <thead>
          <tr>
            <th>Parameter</th><th>Type</th><th>Default</th><th>Notes</th>
          </tr>
        </thead>
        <tbody>
          <tr><td><code>prompt</code></td><td>string</td><td>—</td><td>Max 1,024 tokens. Include audio cues here.</td></tr>
          <tr><td><code>aspectRatio</code></td><td>"16:9" | "9:16"</td><td>"16:9"</td><td></td></tr>
          <tr><td><code>durationSeconds</code></td><td>4 | 6 | 8</td><td>8</td><td>Must be 8 with 1080p, 4K, ref images, or extension.</td></tr>
          <tr><td><code>resolution</code></td><td>"720p" | "1080p" | "4k"</td><td>"720p"</td><td>Must be 720p during video extension.</td></tr>
          <tr><td><code>negativePrompt</code></td><td>string</td><td>—</td><td>No negation words. Plain noun descriptions only.</td></tr>
          <tr><td><code>personGeneration</code></td><td>"allow_all" | "allow_adult"</td><td>"allow_all"*</td><td>*Image inputs: allow_adult only. EU/UK/CH/MENA: allow_adult only.</td></tr>
          <tr><td><code>image</code></td><td>Image object</td><td>—</td><td>Starting frame. Activates image-to-video mode.</td></tr>
          <tr><td><code>lastFrame</code></td><td>Image object</td><td>—</td><td>Ending frame. Requires image also set.</td></tr>
          <tr><td><code>referenceImages</code></td><td>Array (max 3)</td><td>—</td><td>Veo 3.1 only. Forces durationSeconds: 8.</td></tr>
          <tr><td><code>video</code></td><td>Video object</td><td>—</td><td>For extension. Must be from a previous Veo generation.</td></tr>
        </tbody>
      </table>
    </article>
  );
}

function TipsAndLimits() {
  return (
    <article>
      <h2>Tips, Limits & Regional Rules</h2>
      <h3>Latency</h3>
      <p>Minimum: ~11 seconds. Maximum: ~6 minutes during peak hours. Always display an elapsed timer.</p>
      <h3>Video Retention</h3>
      <p>
        Generated videos are stored on Google's servers for <strong>48 hours only</strong>.
        VEO-TOOL stores video bytes locally in IndexedDB — local playback and
        download always work. However, videos older than 48h cannot be used for
        extension via the API. Videos flagged ⚠ Expired cannot be extended.
      </p>
      <h3>SynthID Watermarking</h3>
      <p>All Veo videos include an invisible SynthID watermark. This cannot be disabled.</p>
      <h3>Extension Limits</h3>
      <ul>
        <li>Each extension adds up to 7 seconds.</li>
        <li>Maximum 20 extensions per video.</li>
        <li>Input video must be ≤141 seconds.</li>
        <li>Output combines source + extension up to 148s total.</li>
        <li>Resolution during extension is always 720p.</li>
      </ul>
      <h3>Resolution Constraints</h3>
      <ul>
        <li>1080p and 4K require duration = 8s.</li>
        <li>1080p and 4K are not available during video extension.</li>
        <li>Reference images require duration = 8s.</li>
      </ul>
      <h3>Regional Restrictions (EU / UK / CH / MENA)</h3>
      <p>
        In these regions, text-to-video <code>personGeneration</code> is limited
        to <code>allow_adult</code> only. Set your region in ⚙ Settings.
      </p>
    </article>
  );
}
```

---

## Style Guide

### Colour Palette (CSS variables in `src/index.css`)

```css
:root {
  --bg-primary: #0f0f11;
  --bg-secondary: #1a1a1f;
  --bg-card: #22222a;
  --bg-card-hover: #2a2a35;
  --border: #333340;
  --border-active: #5c6bc0;
  --accent: #7c83ff;
  --accent-hover: #9fa4ff;
  --text-primary: #f0f0f8;
  --text-secondary: #9090a8;
  --text-muted: #5a5a70;
  --success: #4caf87;
  --warning: #e9a825;
  --error: #e05252;
  --tab-active-bg: #22222a;
  --tab-active-border: var(--accent);
  --input-bg: #181820;
  --radius-sm: 6px;
  --radius-md: 10px;
  --radius-lg: 16px;
  --shadow: 0 2px 16px rgba(0,0,0,0.5);
}
```

### Typography

- Font: `system-ui, -apple-system, sans-serif`
- Base size: `14px`
- Headings: `16px` (h3), `18px` (h2), `22px` (h1) — all semibold
- Code: `'JetBrains Mono', 'Fira Code', monospace`

### Card Grid

- CSS Grid: `repeat(auto-fill, minmax(220px, 1fr))`
- Card gap: `16px`
- Card border-radius: `var(--radius-md)`
- Hover: `transform: translateY(-2px)` + `box-shadow: var(--shadow)`

### Animations

- Tab switch: `opacity 0.15s ease`
- Card appear: `opacity 0 → 1` over `0.2s` with `translateY(8px → 0)`
- Status bar: slide in from top, `0.2s ease`
- Modal backdrop: `opacity 0 → 0.8` over `0.2s`

---

## Testing Scenarios

### Scenario 1: Basic text-to-video round-trip
1. Enter `VITE_GEMINI_API_KEY` in `.env`.
2. Type a short prompt. Click Generate.
3. Status bar: `submitting → polling (tick) → done`.
4. Video card appears in gallery. ▶ Play opens modal. ⬇ Save downloads `.mp4`.

### Scenario 2: Resolution constraint enforcement
1. Select resolution `1080p`.
2. Verify duration dropdown becomes a static "8s" label.
3. Select `720p` → duration dropdown reappears.

### Scenario 3: Image gallery persist
1. Upload an image on Img → Video tab.
2. Reload the page.
3. Open Img → Video → "Pick from Image Gallery" — image must still appear.

### Scenario 4: Video extension flow
1. Generate a video on Text → Video tab.
2. Click `↗ Extend` on the resulting card.
3. Verify Extend tab opens and source video is pre-populated.
4. Enter prompt. Click Extend.
5. Result card shows `↗ Extension` badge. Source card's `ext ×N` increments.

### Scenario 5: API key missing
1. Remove `VITE_GEMINI_API_KEY` from `.env`, clear localStorage key.
2. Attempt to generate.
3. Error state shows: `"No Gemini API key configured. Open Settings to add your key."`

### Scenario 6: Safety filter block
1. Submit a prompt that triggers Veo's audio safety filter.
2. Error state shows: `"Generation was blocked by safety filters. You have not been charged. Please revise your prompt."`

### Scenario 7: Max extension guard
1. Manually set `extensionCount: 20` on a VideoRecord in IndexedDB (browser DevTools).
2. Reload app. Verify `↗ Extend` button is absent on that card and video is excluded from Extend tab picker.

---

## Accessibility Requirements

- All interactive elements have `:focus-visible` outlines.
- `role="status"` and `aria-live="polite"` on status bar.
- `role="dialog"` and `aria-modal="true"` on all modals.
- `role="tablist"` / `role="tab"` / `aria-selected` on tab bars.
- Image drop zones have `role="button"` + `tabIndex={0}` + keyboard `Enter`/`Space` activation.
- Colour contrast ≥ 4.5:1 for all text on background pairs.
- Modal backdrop click dismisses modal.
- `Escape` key closes all open modals.

---

## Performance Goals

- Initial page load (Vite dev server): < 1s
- IndexedDB read for gallery render: < 200ms for up to 100 records
- Image thumbnail rendering: use `URL.createObjectURL` (no base64 data URLs in `src` attributes for `<img>` elements where possible)
- Avoid re-creating `ObjectURL`s on every render — memoize with `useMemo` keyed on `record.id`
- Video bytes stored as `Uint8Array` / Blob in IndexedDB — not re-encoded to base64 for storage
- Poll interval: 10,000ms (matches API recommendation — do not reduce)

---

## Setup Instructions

```bash
# 1. Scaffold the project
npm create vite@latest veo-tool -- --template react-ts
cd veo-tool

# 2. Install the Gemini SDK
npm install @google/genai

# 3. Create environment file
echo "VITE_GEMINI_API_KEY=your_key_here" > .env

# 4. Implement all files per this spec

# 5. Run the dev server
npm run dev
```

`.gitignore` must include `.env`.

---

*VEO-TOOL TINS Specification — generated March 2026*
*Grounded in: VEO-fast-app-grounding.md*
