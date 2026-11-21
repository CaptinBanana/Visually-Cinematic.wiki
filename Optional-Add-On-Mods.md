# Optional Add-On Mods

The mods listed below are **client-side add-ons** that work alongside **Visually Cinematic** (Fabric `26.3`), but are not bundled in the `.mrpack` due to redistribution licences or visual trade-offs. Because they are client-side only, you do **not** need to install them on a multiplayer server.

---

## 🧩 External Client-Side Mods

Due to redistribution licences, these mods cannot be bundled directly into the Modrinth pack. To use them, download their **Fabric `26.3`** builds from their official pages and add the `.jar` files to your instance :

* **[Cinematic Interactions](https://www.curseforge.com/minecraft/mc-mods/cinematic-interactions)** — Adds animated first-person interactions when using workbenches and utility blocks.
* **[Studious Keybinds](https://www.curseforge.com/minecraft/mc-mods/studious-keybinds)** — Provides an expanded visual overlay for your keybinds.

---

## 🏔️ Level of Detail (LoD) Mods

If you want to push your horizons far beyond vanilla render distances, you can optionally add an LoD mod. These are excluded by default because they introduce visual conflicts with **Better Clouds** and require more system memory *(if you install an LoD mod, consider raising your allocated RAM to **`6 GB – 8 GB`**)*.

### [Voxy](https://modrinth.com/mod/voxy)
A lightweight LoD mod that renders distant terrain smoothly with minimal CPU overhead.
* **Known Issue :** **[Better Clouds](https://modrinth.com/mod/better-clouds)** will render through generated LoDs in the distance.

### [Distant Horizons](https://modrinth.com/mod/distanthorizons)
A popular LoD mod with built-in distant chunk generation.
* **Known Issue :** **[Better Clouds](https://modrinth.com/mod/better-clouds)** will stop rendering altogether when Shaders are enabled.
* **Workarounds :**
  * Disable **Better Clouds** and use **Complementary Shaders – Reimagined's** built-in clouds instead.
  * Alternatively, disable Shaders (`K`) to keep **Better Clouds** active alongside Distant Horizons.

---

## 📥 How to Install Optional Mods

### Modrinth App
1. Open your **Visually Cinematic** instance in the **Modrinth App**.
2. For mods hosted on Modrinth (like **Voxy** or **Distant Horizons**), click **Add content** and install the **Fabric `26.3`** version directly.
3. For external mods (like **Cinematic Interactions** or **Studious Keybinds**), click the **folder icon** in the top right of the instance page to open the instance directory.
4. Drag the downloaded `.jar` files into the `mods/` folder and launch the game.

> **Troubleshooting Note :** If you experience crashes or visual glitches after adding optional mods, test whether the issue still occurs on an unmodified instance before opening a ticket on the **[GitHub Issue Tracker](https://github.com/CaptinBanana/Visually-Cinematic/issues)**.