View the Steam Game Idler documentation at https://steamgameidler.com/docs

### Known Linux Quirks & Limitations

- **`.deb`/`.rpm` vs. AppImage is a trade-off between speed and auto-updates.** `.deb`/`.rpm` run natively on Wayland with no slowdown, but your package manager owns the install, so SGI can't silently update itself. The AppImage supports in-app automatic updates (same as Windows), but runs through a compatibility layer (XWayland) forced on by the AppImage packaging tool as a safety default ([tauri-apps/tauri#8541](https://github.com/tauri-apps/tauri/issues/8541)), which is noticeably slower on a Wayland desktop. Pick `.deb`/`.rpm` for performance, or the AppImage for auto-updates.
- **AppImage taskbar/dock icon shows generic instead of SGI's.** Tray icon is unaffected. Install [Gear Lever](https://github.com/mijorus/gearlever)/AppImageLauncher to fix, or use `.deb`/`.rpm`.
- **No rounded window corners.** Windows gets this for free from Windows 11's window manager; Linux has no equivalent. Cosmetic only.
- **An extra click may be needed right after dragging the window.** A Linux window-manager quirk with undecorated windows, likely related to Tauri's drag-region losing track of the mouse-up event. Just click again.
- **"Reset window position" (tray menu) does nothing.** Wayland doesn't let apps set their own window position at all. Drag the window back manually.
- **TF2, Dota 2, CS2, Left 4 Dead 2, Portal 2, and other game coordinator games** are not unsupported in Achievement Unlocker and Achievement Manager. These need Legacy Sign In, which doesn't exist on Linux. No workaround currently.
- **`gtk-update-icon-cache: generated cache was invalid` message during `.deb` install.** Harmless, icon still displays correctly.