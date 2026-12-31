<h1 align="center"> <picture><source media="(prefers-reduced-motion: reduce)" srcset="./media/readme-banner-static.png" /><img src="./media/readme-banner.png" width="100%" alt="Potassium Executor"></picture> </h1>

<p align="center"> <a href="#runtime-status"><strong>Docs</strong></a>  ·  <a href="#getting-started"><strong>Install & run</strong></a>  ·  <a href="#tags"><strong>Tags</strong></a> </p>

<p align="center"><strong>Roblox executor for Windows 10/11 — Luau scripts, profiles and a clean panel.</strong></p>

Potassium Executor is a Roblox executor for Windows 10 and 11. It ships as a self-contained x64 folder: each copy keeps its own profiles, cache and scripts, so you can run several copies side by side.

The active profile determines which optional modules and Luau libraries load. This keeps idle memory use low when you only need the base runtime. By default, logs and temporary files stay in the package folder. Launch Roblox first, then attach Potassium from its panel.

<p align="center"> <a href="https://sites.google.com/view/potassiium"> <picture> <source media="(prefers-reduced-motion: reduce)" srcset="./media/readme-download-static.png" /> <img src="./media/readme-download.gif" width="456" alt="Download"> </picture> </a> </p>
- Built for the desktop Roblox client on Windows 10 and 11.
- Runs from a folder with no system installer.
- Profiles, cache and logs stay local to each copy.
- A version badge appears in the release header.
Place additional Luau libraries and backends in extensions as needed.
- A warm cache helps the executor panel open faster.
- Lower the preview resolution on less powerful machines.
- Background workers handle hashing and indexing.
- JSON profiles reload as you edit them, without a restart.
- Each copy keeps its own presets and script folders.
- Export and import layouts to share them across machines.

## Runtime status

- Tested on Windows 10 (22H2) and Windows 11 (23H2 and 24H2).
- Works with the desktop Roblox client on the same Windows installation.
- By default, the portable runtime leaves Program Files untouched.
- Each profile controls whether to use an optional GPU backend.

## Getting started

1. Download the latest build from the website.
2. Extract it to a writable folder such as C:\Tools\PotassiumExecutor.
3. Start Potassium.exe, open settings to check the paths, then launch Roblox.
4. Attach Potassium to Roblox, execute your Luau script and save the profile for the next launch.
Each folder works independently. Copy profiles only if you want to share presets across builds.
If the host blocks writes, use an environment variable to redirect the cache to a writable location. Keep the package folder read-only.
```json
{
  "package": "potassium-executor-portable",
  "target": "Potassium Executor",
  "runtime": {
    "architecture": "win64_x86_64",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```
If Potassium works for you, star the repository to keep track of updates. When reporting a bug or a profile issue, include your Windows version, your Roblox version and a brief note about the active backend.
<table> <tr><td><code>PACKAGE_CACHE</code></td><td>Redirects the cache to another folder.</td></tr> <tr><td><code>PACKAGE_PROFILE</code></td><td>Loads a specific profile file at startup.</td></tr> <tr><td><code>PACKAGE_LOG_LEVEL</code></td><td>Accepts <code>info</code>, <code>debug</code> or <code>trace</code>.</td></tr> </table>

Unset variables use the defaults stored alongside the executable.
```
./
  Potassium.exe
  profiles/
  cache/
  logs/
  extensions/
  media/

```
By default, everything stays in this folder tree. Leave system directories untouched.
- Panel won’t open — Check that the Visual C++ runtime is installed.
- Executor won’t attach — Launch Roblox first, then start Potassium.exe. Make sure both run at the same privilege level.
- Missing GPU drivers — The runtime falls back to the CPU.
- Corrupt profile — The runtime renames the damaged JSON file with a .bad suffix and creates a blank profile.
- Before filing an issue — Check the latest session in ./logs/.
- A clean, responsive executor panel for Luau scripts.
- Predictable startup without a system-wide installer.
- Separate configurations so copies can run side by side.
- Optional modules that load only when the active profile needs them.
- Straightforward updates using full archives without in-place patching.
1. Download the latest build from the website.
2. Extract it to a writable folder you control.
3. Run Potassium.exe, attach to Roblox and save a profile.
4. For large libraries, redirect the cache if needed.
5. Keep the previous folder until you confirm the new build works.
- Use a separate folder for each test run.
- Disable writes to the binary folder when policy requires it.
- Collect logs only from the local logs folder.
- Back up profiles before mixing them across major versions.

## Tags

[`roblox`](https://github.com/topics/roblox) · [`luau`](https://github.com/topics/luau) · [`lua`](https://github.com/topics/lua) · [`script-executor`](https://github.com/topics/script-executor) · [`potassium-executor`](https://github.com/topics/potassium-executor) · [`potassium`](https://github.com/topics/potassium) · [`windows`](https://github.com/topics/windows) · [`pc`](https://github.com/topics/pc) · [`reverse-engineering`](https://github.com/topics/reverse-engineering) · [`game-modding`](https://github.com/topics/game-modding) · [`scripting`](https://github.com/topics/scripting) · [`lua-executor`](https://github.com/topics/lua-executor) · [`roblox-mod`](https://github.com/topics/roblox-mod) · [`roblox-scripting`](https://github.com/topics/roblox-scripting) · [`luau-executor`](https://github.com/topics/luau-executor) · [`potassium-mod`](https://github.com/topics/potassium-mod) · [`potassium-setup`](https://github.com/topics/potassium-setup) · [`executor-tool`](https://github.com/topics/executor-tool) · [`game-development`](https://github.com/topics/game-development) · [`software-tool`](https://github.com/topics/software-tool)

<picture><source media="(prefers-reduced-motion: reduce)" srcset="./media/readme-footer-static.png" /><img src="./media/readme-footer.png" width="100%" alt=""></picture>
