## Prerequisites
- Node.js and npm
- Rust and Cargo
- Visual Studio Build Tools and .NET SDK

## Steps
1. **Clone**: `git clone https://github.com/probablyraging/steam-game-idler.git`
2. **Install deps**: `cd ./steam-game-idler` & `npm install`
3. **Build idler**: `msbuild ./idler-csharp/idler.csproj`
	* Outputs to `/libs` dir in `/src-tauri`
4. **Build achievement unlocker**: `msbuild ./achievement-unlocker-chsarp/AchievementUnlocker.csproj`
	* Outputs to `/libs` dir in `/src-tauri`
5. **Build app**: `npm run tauri build`
    * Outputs to `/src-tauri/target/release/bundle`