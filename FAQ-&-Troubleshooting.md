# FAQ & Troubleshooting

This page answers common questions about **Visually Cinematic** (Fabric `26.3`) and covers quick fixes for performance, visual, and launch issues.

---

## ❓ Frequently Asked Questions

### Can I add OptiFine to this modpack?
> No — do **not** install OptiFine. **Visually Cinematic** already includes **Sodium**, **Iris Shaders**, **Continuity**, **[EMF] Entity Model Features**, and **[ETF] Entity Texture Features**, which provide full shader and resource pack support with significantly better performance and stability.

### Can I join a vanilla multiplayer server with this pack?
> No. Because the pack includes world-generation mods (**Tectonic**, **Terralith**, **Continents**, **Incendium Legacy**, **Nullscape**) and survival content mods (**Farmer's Delight Refabricated**, **Traveler's Backpack**, **Naturalist**), both the server and all connecting players must run **Visually Cinematic**. See **[[Server Setup]]** for hosting instructions.

### Will updating the modpack overwrite my settings or keybinds?
> No. **Config Manager**, **Default Options**, and **Packed Packs** only apply defaults on a fresh install. Your world saves, screenshots, **Modrinth Synced Game Options**, and any in-game config tweaks you make are preserved across updates.

### Can I turn off shaders or use a different shader pack?
> Yes. Press `K` in-game to toggle shaders on or off instantly, or press `I` (or go to **Options → Video Settings → Shader Packs**) to adjust settings or switch shader packs.

### Why aren't Voxy or Distant Horizons included by default?
> Both LoD mods currently have rendering conflicts with **Better Clouds** and require extra system memory. You can still add either one yourself — see **[[Optional Add-On Mods]]** for install steps and workarounds.

---

## 🛠️ Common Issues & Fixes

### Lag Spikes, Stuttering, or Low FPS
* **Check your RAM allocation :** Make sure your launcher is set to **`4 GB – 6 GB`** (`4096 MB – 6144 MB`). Allocating more than **`8 GB`** often causes periodic garbage-collection stutter spikes.
* **Lower the shader profile :** Open **Options → Video Settings → Shader Packs → Shader Pack Settings → Profile** and step down to **Low** or **Potato**.
* **Trim shadow and simulation distance :** Inside **Shader Pack Settings → Performance**, reduce **Shadow Distance** to `6–8 chunks`, and keep **Simulation Distance** at `8–10 chunks` in Video Settings.
* **Check background FPS cap :** **Dynamic FPS** intentionally lowers frame rates when Minecraft is unfocused or minimised — this is normal behaviour.

### Mob Animations or Resource Packs Look Broken
If mobs look distorted, textures are missing, or animations stop playing, your resource pack load order may have been changed :
1. Open **Options → Resource Packs**.
2. Use the **Packed Packs** profile selector to re-apply the default **Visually Cinematic** profile.
3. Click **Done** to reload resources in the intended order.

### Better Clouds Disappeared or Renders Through Distant Terrain
This happens if you manually added an LoD mod :
* **With Distant Horizons :** **Better Clouds** stops rendering when shaders are enabled. Either switch to **Complementary Shaders – Reimagined's** built-in clouds, or disable shaders (`K`).
* **With Voxy :** **Better Clouds** can render through distant LoD terrain.

### First-Person Camera or Animations Feel Too Strong
If the camera sway or first-person body feels disorienting, you can tone them down or disable them anytime :
* **Camera sway :** Open **Mod Menu** → **Camera Overhaul** to reduce or disable banking and pitch motion.
* **First-person animations :** Press `F8` to open the **Punchy!** menu and adjust animation intensity.
* **First-person body :** Open **Mod Menu** → **First-person Model** to tweak offsets or toggle it off.

### Game Crashes on Launch or Mid-Game
1. **Check Crash Assistant :** **Visually Cinematic** includes **Crash Assistant**, which will often flag the exact mod or conflict responsible when a crash occurs.
2. **Update GPU drivers :** Outdated graphics drivers (especially on AMD OpenGL stacks) are a common cause of shader and rendering crashes.
3. **Test without extra mods :** If you added optional mods or resource packs, temporarily disable them to see if the crash still happens on an unmodified instance.

---

## 🐛 Reporting a Bug

If none of the fixes above resolve your issue, open a ticket on the **[GitHub Issue Tracker](https://github.com/CaptinBanana/Visually-Cinematic/issues)** and include :

1. **Pack Version** (e.g., `v1.0.0`)
2. **Allocated RAM** and **Hardware / OS** (CPU, GPU, and Windows / macOS / Linux)
3. **Whether you added extra mods or resource packs**
4. **Logs :** Upload your `latest.log` (from `logs/`) or crash report (from `crash-reports/`) to **[mclo.gs](https://mclo.gs/)** and paste the link in your report
5. **Steps to Reproduce** what happened before the crash or bug