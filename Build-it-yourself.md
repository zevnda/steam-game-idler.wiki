## Prerequisites
- [Node.js](https://nodejs.org/en/download/prebuilt-installer) >= 18.0
- [Rustup](https://www.rust-lang.org/tools/install)
- [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) with .NET SDK and MSBuild >= 14.0

## Steps
1. **Clone:** 
   - `git clone https://github.com/probablyraging/steam-game-idler.git`
2. **Install deps:**
   - `cd ./steam-game-idler` & `npm install`
3. **Build libs:**
   - `msbuild ./libs/steam-utility/SteamUtility.csproj`
     - Outputs to `/src-tauri/libs/`
4. **Create env files:**
   - Create a `.env.dev`, `.env.prod` and `.env.local` file in the root of the project
   - Add a `KEY` variable containing your [Steam Web API Key](https://steamcommunity.com/dev/apikey) to both `.env.dev` and `.env.prod` files
     - Example `KEY=C64E0*********788ED`
   - Add a `MONGO_SRV` variable containing your MongoDB SRV string to both `.env.dev` and `.env.prod` files
     - Example `MONGO_SRV=mongodb+srv://<user>:<password>@<database>.mongodb.net/`
5. **Build app:**
   - `npm run tauri build`
     - Outputs to `/src-tauri/target/release/bundle/`