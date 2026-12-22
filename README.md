# Color Picker — Chrome Extension

A Manifest V3 Chrome extension that opens a color picker from the browser toolbar. It uses the browser's `EyeDropper` API to sample a color from the active tab, shows the selected hex value in the popup, and attempts to copy that value to the clipboard.

## Features

- Toolbar popup with a color-picking action.
- Uses `chrome.scripting` to run the picker against the active tab.
- Displays the returned sRGB hex color.
- Attempts to copy the selected value to the clipboard.
- Stores a default color with `chrome.storage.sync`.
- Includes an options page.

## Project files

- `manifest.json` — Manifest V3 configuration and permissions
- `colorPicker.html`, `color-picker.css`, `colorPicker.js` — popup UI and behavior
- `background.js` — service worker and default setting
- `options.html` — extension options page
- `icon16.png`, `icon32.png`, `icon48.png` — extension icons

## Install locally

1. Clone or download this repository.
2. Open `chrome://extensions`.
3. Enable **Developer mode**.
4. Click **Load unpacked** and select this repository folder.
5. Pin the extension and open it on a page where color sampling is supported.

The project uses browser APIs and has no package-manager build step in the current repository.

## Browser requirements

The picker relies on the `EyeDropper` Web API. Availability depends on the browser and secure-context support. The extension also requests `activeTab`, `scripting`, and `storage` permissions.

## Screenshots

![Color picker screenshot](https://user-images.githubusercontent.com/102310770/178105069-5e7f0ac5-65ac-499b-a6d1-4b2f94857a86.png)

![Color picker output](https://user-images.githubusercontent.com/102310770/178105151-1127354f-53e5-4f1f-8460-2171d5063754.png)
