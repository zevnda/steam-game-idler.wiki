View the Steam Game Idler documentation at https://steamgameidler.com/docs

### Known Linux Quirks & Limitations

- **Performance depends on your system's WebKitGTK version.** SGI draws its interface with WebKitGTK. Version 2.52 or newer runs smoothly; older versions (e.g. Ubuntu 22.04, Linux Mint 21, Debian 12) are noticeably slower, so SGI automatically turns off some decorative animations there. `.deb`/`.rpm` always use your system's WebKitGTK. From v6.2.9 the AppImage does too whenever one is installed, falling back to an older built-in copy otherwise, so if the AppImage feels slow, install your distro's WebKitGTK package (`libwebkit2gtk-4.1-0` on Debian/Ubuntu, `webkit2gtk4.1` on Fedora, `webkit2gtk-4.1` on Arch) and restart SGI. AppImages before v6.2.9 always used the slower built-in copy.
- **`.deb`/`.rpm` vs. AppImage.** The AppImage supports in-app automatic updates (same as Windows). `.deb`/`.rpm` are owned by your package manager, so SGI can't update itself, but they integrate with your desktop's app launcher. Performance is the same on either from v6.2.9 (see above).
- **AppImage taskbar/dock icon shows generic instead of SGI's.** Tray icon is unaffected. Install [Gear Lever](https://github.com/mijorus/gearlever)/AppImageLauncher to fix, or use `.deb`/`.rpm`.
- **No rounded window corners.** Windows gets this for free from Windows 11's window manager; Linux has no equivalent. Cosmetic only.
- **An extra click may be needed right after dragging the window.** A Linux window-manager quirk with undecorated windows, likely related to Tauri's drag-region losing track of the mouse-up event. Just click again.
- **"Reset window position" (tray menu) does nothing.** Wayland doesn't let apps set their own window position at all. Drag the window back manually.
- **TF2, Dota 2, CS2, Left 4 Dead 2, Portal 2, and other game coordinator games** are not supported in Achievement Unlocker and Achievement Manager. These need Legacy Sign In, which doesn't exist on Linux. No workaround currently.
- **`gtk-update-icon-cache: generated cache was invalid` message during `.deb` install.** Harmless, icon still displays correctly.
