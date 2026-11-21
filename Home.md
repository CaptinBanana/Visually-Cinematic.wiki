# Welcome to the Visually Cinematic Wiki

This wiki covers installation, recommended settings, keybind references, server setup, and troubleshooting for **Visually Cinematic** (Fabric `26.3`).

* **Modrinth Project :** [Visually Cinematic on Modrinth](https://modrinth.com/modpack/visuallycinematic)
* **Report a Bug or Crash :** [GitHub Issue Tracker](https://github.com/CaptinBanana/Visually-Cinematic/issues)

---

## 📚 Wiki Contents

* **[[Installation & Performance]]** — RAM allocation, shader toggles, and FPS tuning tips.
* **[[Server Setup]]** — How to host a multiplayer server with custom terrain and survival mods.
* **[[Keybinds & Controls]]** — Default mod shortcuts and how to customise them safely.
* **[[Optional Add-On Mods]]** — Compatible client-side mods that are not bundled in the pack.
* **[[FAQ & Troubleshooting]]** — Fixes for common launch, shader, and resource pack issues.

---

## ⚙️ Quick Start & Recommended Settings

* **Minecraft & Loader :** `26.3` on **Fabric**
* **Recommended RAM :** `4 GB – 6 GB` allocated in your launcher *(avoid allocating more than `8 GB`, as excess heap memory can cause garbage-collection stutter)*
* **Shaders :** **Complementary Shaders – Reimagined** is bundled by default. You can toggle shaders anytime via **Options → Video Settings → Shader Packs** or by pressing `K`.
* **Multiplayer :** **Required on both Client and Server** due to world-generation mods (**Terralith**, **Tectonic**, **Continents**) and content mods (**Farmer's Delight Refabricated**, **Traveler's Backpack**).

---

## 🛠️ How Pre-Configured Settings Work

Visually Cinematic uses three background tools so your personal settings stay intact across modpack updates :

1. **Resource Pack Order ([Packed Packs](https://modrinth.com/mod/packed-packs)) :** Automatically applies the intended load order for all bundled resource packs on first launch. You can create your own pack profiles anytime in **Options → Resource Packs**.
2. **Mod Keybinds ([Default Options](https://modrinth.com/mod/default-options)) :** Resolves overlapping mod shortcuts on first launch without overwriting your personal **Modrinth Synced Game Options**.
3. **Update-Safe Configs ([Config Manager](https://modrinth.com/mod/configmanager)) :** Applies tuned mod and shader presets on a fresh install while keeping any in-game changes you make intact when updating to newer pack versions.

---

## 🧩 Optional Add-On Mods

Because of redistribution licences, the following compatible client-side mods are not bundled in the `.mrpack`. If you want to use them, download their Fabric `26.3` builds from their official pages and drop the `.jar` files into your instance's `mods` folder :

* **[Cinematic Interactions](https://www.curseforge.com/minecraft/mc-mods/cinematic-interactions)** — Animated first-person interactions with workbenches.
* **[Studious Keybinds](https://www.curseforge.com/minecraft/mc-mods/studious-keybinds)** — Expanded keybind visuals.

The following client-side LoD mods are also not bundled in the `.mrpack` due to visual trade-offs :

* **[Voxy](https://modrinth.com/mod/voxy)** — Lightweight LoD mod. *Causes rendering issues with [Better Clouds](https://modrinth.com/mod/better-clouds) rendering through generated LoDs.*
* **[Distant Horizons](https://modrinth.com/mod/distanthorizons)** — LoD mod with in-built chunk generation. *Causes [Better Clouds](https://modrinth.com/mod/better-clouds) to stop rendering when Shaders are enabled.*
  * **Workaround :** Use your shader's built-in clouds instead of **Better Clouds**, or disable Shaders to keep **Better Clouds**.

*(See **[[Optional Add-On Mods]]** for more details.)