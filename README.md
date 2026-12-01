# South Park Bloodbath RTX — HTML5 port

This repository builds a browser version from the Windows release package attached to the GitHub Release.

## Build it

1. Open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.
2. Open **Actions → Build South Park Bloodbath HTML5**.
3. Choose **Run workflow**, keep the release tag as `v1.0.0`, and start it.
4. When both jobs succeed, open:

   https://redev325.github.io/Sthpbbfnf/

The workflow downloads `fnf.bloodbath.RTX.fix.zip`, checks out Psych Engine 0.6.3, prepares the packaged mod resources, compiles the HTML5 target, and deploys the result to GitHub Pages.

## Browser shader support

- The complete packaged shader collection and its companion files are preserved under `shader-source-archive/`, outside the game's startup preload.
- The deployed archive includes `shader-source-archive/catalog.json`, which indexes the preserved files and distinguishes GLSL candidates from desktop ReShade sources.
- The current Bloodbath chart runtime embeds the shader sources referenced by its gameplay scripts. Shader programs are created only when an effect becomes active, then reused from cache.
- Only chart-referenced shader sources enter Lime's runtime asset manifest. Unrelated archive files are not downloaded or compiled when the game starts.
- ReShade `.fx` / `.fxh` files are preserved as source material; they are desktop ReShade effects and are not executable as-is by the browser's WebGL renderer. Additional GLSL candidates are being evaluated before they are connected to gameplay.
- The browser port does not execute the mod's LuaJIT scripts. Chart-specific stage choreography, custom events, and shader timelines are implemented in the HTML5 compatibility layer instead.

## Current port limitations

- The supplied ZIP is a Windows Psych Engine 0.6.3 runtime plus mod resources, not the original Haxe source project or a prebuilt HTML5 export.
- The browser build embeds the Bloodbath chart, characters, images, stage data, and instrumental track.
- The release does not include a vocal track, so the chart is set to instrumental-only playback.
- A successful compile/deploy is not the same as a fully verified playthrough. Test the browser build and inspect the Actions log before treating it as complete.

The Windows executable, Windows DLLs, and other desktop-only binaries are not copied into the web build.
