# Installation & Performance

This guide covers installing **Visually Cinematic** (Fabric `26.3`), allocating the right amount of memory, and tuning shaders and video settings for smooth frame rates.

---

## 📥 Installation

### Modrinth App (Recommended)
1. Open the **Modrinth App** and search for **Visually Cinematic** under **Modpacks** *(or click the `+` icon → **Import from file** if installing a `.mrpack` manually)*.
2. Click **Install** and wait for Modrinth to download all mods, resource packs, and **Complementary Shaders – Reimagined**.
3. *(Optional)* If you use Modrinth's **Synced Game Options**, leave it enabled — the pack's keybinds and configs are designed to apply without overwriting your personal settings.
4. Click **Play**. On first launch, **Packed Packs** automatically orders all resource packs and **Config Manager** applies the default presets.

> **Important :** Do **not** add OptiFine to this modpack. **Visually Cinematic** already includes **Sodium**, **Iris Shaders**, **Continuity**, **EMF**, and **ETF**, which provide full shader and resource pack support with significantly higher performance.

---

## 🧠 Memory (RAM) Allocation

* **Recommended :** **`4 GB – 6 GB`** (`4096 MB – 6144 MB`)
* **Minimum :** **`3 GB`** *(with shaders disabled or set to Low)*
* **Maximum :** Avoid allocating more than **`8 GB`** — excess heap memory can cause noticeable Java garbage-collection stutter spikes during chunk generation.

### How to Set RAM in the Modrinth App
1. Open your **Visually Cinematic** instance page and click the **Options** gear icon in the top right.
2. Scroll to **Java and memory** and enable **Custom memory allocation**.
3. Drag the slider to **`4096 MB – 6144 MB`**, then close the settings window.

---

## 🎞️ Shader & FPS Tuning Tips

**Complementary Shaders – Reimagined** is bundled by default with a customised balanced preset. If you want higher frame rates on a laptop or mid-range GPU, adjust these settings in order of impact :

1. **Lower the Shader Profile :**
   * Open **Options → Video Settings → Shader Packs (Iris) → Shader Pack Settings → Profile**.
   * Step down from **High** or **Medium** to **Low** or **Potato** — this keeps atmospheric lighting, water reflections, and colour grading while dramatically reducing GPU load.
2. **Reduce Shadow Distance :**
   * Inside **Shader Pack Settings → Performance**, lower **Shadow Distance** to `6–8 chunks` (or set **Real-Time Shadows** to **Low**).
3. **Balance Render vs. Simulation Distance :**
   * Because **Terralith** and **Tectonic** generate tall mountains and deep valleys, keep **Simulation Distance** at `8–10 chunks` even if you raise **Render Distance** to `12–16 chunks`.
4. **Toggle Shaders Instantly :**
   * Press `K` at any time in-game to toggle shaders off during heavy building or exploring, and press `K` again to turn them back on.
5. **Tweak BetterGrassify :**
   * Open **Options → Video Settings → General (BetterGrassify) → Better Grass Mode**.
   * Step down from **Fancy** to **Fast** or **Off**.

---

## ⚡ Built-In Optimisation Stack

You do not need to install extra performance mods — **Visually Cinematic** already pre-configures a full Fabric optimisation suite :

* **Rendering & Lighting :** **Sodium**, **Sodium Extra**, **Reese's Sodium Options**, **ImmediatelyFast**, and **ScalableLux**
* **World, Chunk & Threading Engine :** **Lithium**, **Concurrent Chunk Management Engine (C2ME)**, **Async**, and **AsyncParticles**
* **Culling & Entity Load :** **Entity Culling**, **More Culling**, **Optimized Block Entities [OBE]**, **Clumps**, and **Let Me Despawn**
* **Memory & Window Management :** **FerriteCore**, **ModernFix-mVUS**, **BadOptimizations**, **Debugify**, **Ixeris**, **FastQuit**, **Remove Reloading Screen**, and **Dynamic FPS** *(automatically reduces FPS when Minecraft is minimised or in the background)*

---

## 🔁 Updating the Modpack Safely

When a new version of **Visually Cinematic** is released on Modrinth :

1. Click **Update** on your instance in the Modrinth App.
2. Your world saves, screenshots, personal `options.txt` video/keybind settings, and customised mod settings are preserved automatically.