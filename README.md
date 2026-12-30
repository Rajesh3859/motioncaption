# MotionCaption — Standalone Preview (Stage 2: Complete Subtitle Editor UI)

Interactive animated subtitle editor interface built with **React 19**, **Vite 8**, **JavaScript**, **CSS custom properties**, and **Lucide React**. Kept strictly decoupled from future Adobe Premiere Pro UXP integration (`apps/premiere-plugin/`).

## Running Locally

From `apps/standalone-preview`:

```bash
npm install
npm run dev
```

## Lint & Production Build

```bash
npm run lint
npm run build
npm run preview
```

## Stage 2 Capabilities

- **AppHeader:** editable project name, live save status indicator, undo/redo history controls, play/pause, export, settings, and profile popover.
- **Sidebar:** collapsible navigation for Captions, Styles, Animations, Emojis, Export, and Settings.
- **SubtitlePanel & SubtitleItem:** add, delete, duplicate, search, edit text and start/end times, duration display, and inline validation warnings.
- **WordEditor:** select, edit text, adjust start/end times, add, delete, and reorder words in the selected subtitle.
- **PreviewPanel:** responsive 16:9 dark video placeholder with live caption styling, active word highlight, position/alignment controls, playback timer, and scaling options (`Fit`, `50%`, `75%`, `100%`).
- **PropertiesPanel:** Typography, Text Appearance, Position, selectable Animation Preset cards (`Word Reveal`, `Karaoke`, `Pop Up`, `Bounce`, `Fade`, `Typewriter`), and offline EmojiPicker with search and recently used emojis.
- **TimelinePanel:** horizontal subtitle blocks positioned by time, start/end labels, selection sync, interactive playhead scrubber, zoom controls, and horizontal scroll.
- **State Architecture:** `useProject`, `useSubtitles`, `useCaptionStyle`, and `useHistory`.

## Not Included Yet (Stage 3+)

- Full animation engine rendering
- Export file generation (SRT, VTT, JSON)
- Real video/audio media loading
- Backend, accounts, and Adobe Premiere Pro UXP integration
