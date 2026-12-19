# Codex UI Building Blocks

A local TypeScript toolkit for adding small, UI-only modules to the Codex desktop renderer. It provides toolbar actions, a shared right drawer, and vertically stacked popovers. Chat and workspace backgrounds are supported. A Apple Music popover controls the Music app.

![alt text](assets/pci.png)

To add a chat background, place one `chat-background.png`, `.jpg`, `.jpeg`, `.webp`, or `.gif` file in `src/modules/chat-background/`. To add a separate workspace background, place one `workspace-background.png`, `.jpg`, `.jpeg`, `.webp`, or `.gif` file in `src/modules/workspace-background/`. Run `npm run inject` after adding or removing an image. The workspace image spans the app window; the chat image stays on chat surfaces. Images are stored locally in the app. The chat image is displayed at 30% opacity and the workspace image at 45%.

The core manages renderer discovery, module lifecycle, and layout. Modules do not call Codex tools, submit messages, or change conversation data. Each module owns any future data source it needs.

## Run locally

On macOS, run `scripts/create-macos-launcher.sh` once to add **Codex UI Launcher** to `~/Applications` and the Desktop. Open that app icon to launch ChatGPT with the localhost CDP endpoint, build the current UI bundle, inject it, and start the local Apple Music bridge. The launcher runs without a Terminal window. If ChatGPT is already open without the endpoint, quit it and click the launcher again. macOS may ask you to allow automation of Music.

Start the ChatGPT desktop app in Codex mode with CDP bound to localhost:

```sh
/Applications/ChatGPT.app/Contents/MacOS/ChatGPT \
  --remote-debugging-address=127.0.0.1 \
  --remote-debugging-port=9335
```

Then build, test, list targets, and inject:

```sh
npm install
npm run typecheck
npm test
npm run build
npm run targets
npm run inject -- --target <target-id>
```

If there is exactly one main `app://` renderer, injection can select it automatically with `npm run inject`. On macOS, this also starts the Apple Music bridge. For direct bridge control, `npm run music-bridge` starts the helper in the foreground. Restarting the app clears runtime injections and ends the bridge. Keep CDP bound to localhost; it grants control of the renderer.

## Add a module

Implement `UiModule` in `src/modules/<module-name>/index.ts`, then add it to the available module list in `src/entrypoints/renderer.ts` and add its ID to root `modules.json`. Each enabled module activates with a context and can return a cleanup function. A module can register a `UiPanel` or `UiPopover`, or use the chat background slot; see the existing modules for examples. Panels and popovers provide a toolbar label and icon, `mount(ShadowRoot)`, and optional CSS. A panel also provides a drawer title. Shadow roots keep module CSS local while inheriting Codex fonts and CSS variables.

Remove an ID from `modules.json` to disable that module. Rebuild and inject after editing the file. Imports stay static, so disabled module code remains in the bundle.

Core supports named toolbar, right-drawer, and popover slots. Popover actions sit beside the native summary action. Open popovers stack below the native summary at its width; closing the summary closes the injected popovers. Their toolbar buttons toggle them, and Escape closes the last opened popover. Do not make modules depend on Codex selectors. Add new slots through the Codex adapter after inspecting and documenting the renderer hook.

## Structure

- `src/cdp/`: CDP connection and target discovery.
- `src/codex/`: main renderer selection and toolbar/layout adapter.
- `src/core/`: module contracts, registry, and shared drawer lifecycle.
- `src/modules/`: statically registered feature modules.
- `src/music/`: Apple Music bridge protocol and macOS Music app access.
- `src/entrypoints/`: browser renderer entrypoint.
- `src/cli/`: local injection command.
- `tests/`: module behavior and a mock Codex layout fixture.

See [IMPLEMENTATION_NOTES.md](IMPLEMENTATION_NOTES.md) for confirmed runtime details and version-specific findings. Update it when implementation work confirms a non-trivial detail.
