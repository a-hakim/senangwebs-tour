---
name: senangwebs-tour
description: A-Frame based 360-degree virtual tour system with a visual no-code editor and a lightweight embeddable viewer.
version: 1.0.21
package: senangwebs-tour
---

# SenangWebs Tour (SWT)

## Quick Reference

- **Purpose**: 360-degree virtual tour viewer and visual editor built on A-Frame WebVR
- **Entry**: `src/index.js` (viewer) and `src/editor/editor-entry.js` (editor) → `dist/swt.js` (browser), `dist/swt.cjs` (main), `dist/swt.esm.js` (module), `dist/swt.min.js`, `dist/swt-editor.js`, `dist/swt-editor.min.js`, `dist/swt-editor.css`, `dist/swt-editor.min.css`
- **Global**: `SWT` (namespace; the viewer class is `SWT.Tour`)
- **Dependencies**: `@bookklik/senangstart-icons`; peer: `aframe ^1.7.1`
- **Scripts**: `npm run build`, `npm run dev`, `npm run serve`

## Workflow

Work from the repository root. Read `README.md`, `package.json`, and the source files you will touch before editing. Match existing patterns and the `swt-` CSS prefix. **A-Frame/WebVR library — verify 360 rendering and hotspot interaction after changes.**

More detailed guides live in `.agent/skills/`: `architecture.md`, `tour_creation.md`, and `editor_development.md`.

## HTML Data Attributes

Editor markup:

| Attribute | Description | Default |
|---|---|---|
| `data-swt-editor` | Marks the editor container (required) | - |
| `data-swt-auto-init` | Auto-initialize on DOMContentLoaded | `false` |
| `data-swt-project-name` | Initial project name | `"Untitled Tour"` |
| `data-swt-auto-save` | Enable LocalStorage auto-save | `false` |
| `data-swt-auto-save-interval` | Auto-save interval (milliseconds) | `30000` |
| `data-swt-scene-list` | Scene list panel container | - |
| `data-swt-preview-area` | A-Frame preview container | - |
| `data-swt-properties-panel` | Hotspot properties panel | - |

## JavaScript API

### Viewer

```js
const tour = new SWT.Tour(sceneElement, config)
// config: { scenes: [{ id, panorama, hotspots: [...] }] }

tour.start()
tour.navigateTo(sceneId)
tour.getCurrentSceneId()
tour.destroy()
tour.addEventListener('tour-started' | 'scene-loading' | 'scene-loaded' | 'hotspot-activated', callback)
```

`start()` and `navigateTo()` return promises. A tour instance can be restarted by calling `start()` again, including after `destroy()`. `destroy()` is idempotent.

### Editor

```js
// Editor classes
TourEditor              // main editor controller
SceneManagerEditor      // scene CRUD
HotspotEditor           // hotspot placement/editing
PreviewController       // live preview
UIController            // UI panels
ProjectStorageManager   // save/load projects
ExportManager           // export to JSON or standalone HTML
```

## Scene/Hotspot Data Model

```js
{
  scenes: [{
    id: 'scene1',
    panorama: 'url-to-360-image.jpg',
    hotspots: [{
      position: { x, y, z },
      action: { type: 'navigateTo', target: 'scene-id' },
      appearance: { color, scale },
      tooltip: { text: 'Hotspot label' },
      cameraOrientation: { x, y, z }
    }]
  }]
}
```

## Focus Areas

- A-Frame scene management: panorama spheres, camera rig, hotspot entities
- Visual editor: click-to-place hotspots on 360 panoramas, drag to reposition
- Lightweight viewer: 12KB minified, standalone HTML export
- Hotspot interactions: navigate between scenes, open links, show info panels
- Mobile and VR-ready: works with Cardboard, Oculus, etc.
- JSON export/import for project portability
- Asset loading: progressive panorama loading

## Implementation Guidance

- Preserve backward compatibility for all API method names, event names, and data model structure
- Preserve viewer lifecycle behavior: repeated `start()` calls and `start()` after `destroy()` must work
- Keep `destroy()` safe to call more than once
- A-Frame is a peer dependency — never bundle it; declare clearly
- Keep the version comment in `src/index.js` in sync with `package.json`
- Test 360 rendering on desktop and mobile browsers
- Verify hotspot click accuracy at various viewport sizes
- Editor state persistence: save/load must maintain scene order, hotspot positions

## Validation

```bash
npm run build      # rollup build
npm run serve      # http-server on port 8080 for manual testing
```

There is no unit test script yet.

Ask the user before running any unit tests, including scripts that run them, unless they have already allowed it in this session.
