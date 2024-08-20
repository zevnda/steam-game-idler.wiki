## Prerequisites
- Node.js and npm
- Rust and Cargo
- Visual Studio Build Tools and .NET SDK

## Steps
1. **Clone**: `git clone https://github.com/probablyraging/steam-game-idler.git`
2. **Install deps**: `cd ./steam-game-idler` & `npm install`
3. **Build libs**: `msbuild ./libs/idler/idler.csproj` & `msbuild ./libs/achievement-unlocker/achievementunlocker.csproj`
   - Outputs to `/src-tauri/libs/`
4. **Build app**: `npm run tauri build`
    * Outputs to `/src-tauri/target/release/bundle/`