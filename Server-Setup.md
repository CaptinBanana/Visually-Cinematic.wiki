# Server Setup

Because **Visually Cinematic** includes custom world generation (**Tectonic**, **Terralith**, **Continents**, **Streams Reflowing**, **Incendium Legacy**, **Nullscape**, and **Dungeons and Taverns**) alongside survival content mods (**Farmer's Delight Refabricated**, **Traveler's Backpack**, **Naturalist**, and **Variants&Ventures**), **both the server and all connecting players must run the modpack**.

---

## ⚙️ Server Requirements

* **Minecraft & Loader :** `26.3` on **Fabric Server**
* **Recommended RAM :**
  * **2 – 5 players :** `4 GB – 6 GB`
  * **6 – 10+ players :** `6 GB – 8 GB`
  * *(Avoid allocating excessive heap memory beyond what your player count needs, as large heaps can cause garbage-collection lag spikes.)*

---

## 📥 Installing the Server

### Option 1 : Automated Install via `.mrpack` (Recommended)
Many Minecraft server hosts support importing Modrinth `.mrpack` files directly, or you can use a tool like **[mrpack-install](https://github.com/nothub/mrpack-install)** on a self-hosted machine :

1. Download the latest **Visually Cinematic** `.mrpack` from the Modrinth project page.
2. Upload or import the `.mrpack` through your host's modpack installer (or run `mrpack-install` in your server directory).
3. Client-only mods (shaders, UI, camera, and audio mods) are skipped automatically.
4. Accept the EULA in `eula.txt` (`eula=true`) and start the server.

### Option 2 : Manual Setup
If you are building the server folder manually from your client instance :

1. Install the **Fabric Server** for Minecraft `26.3` into a fresh folder.
2. Copy the `mods/` and `config/` folders from your **Visually Cinematic** instance into the server directory.
3. **Remove client-only mods** from the server's `mods/` folder before launching — such as **Sodium**, **Iris Shaders**, **Better Clouds**, **Camera Overhaul**, **Sound Physics Remastered**, **AmbientSounds**, **Punchy!**, **EclipseUI**, and any resource packs or shader packs.
4. Start the server once to generate `eula.txt`, set `eula=true`, and restart.

---

## 🛠️ Recommended `server.properties` Settings

Adjusting a few defaults in `server.properties` will keep performance smooth and prevent false-positive kicks :

```properties
view-distance=10
simulation-distance=8
allow-flight=true

```

* **`view-distance=10` & `simulation-distance=8` :** Balances sweeping **Tectonic** and **Terralith** horizons with manageable CPU load from wildlife (**Naturalist**) and structures.
* **`allow-flight=true` :** Strongly recommended so players gliding with **Do a Barrel Roll** are not accidentally kicked by vanilla's anti-flight check.

---

## 🌍 Pre-Generating Your World with Chunky (Highly Recommended)

Generating large mountains, rivers, and overhauled structures on the fly can cause noticeable lag when multiple players explore in different directions. **Chunky** is already bundled in the pack to solve this.

Before inviting players onto a new world, run these commands in the server console :

```text
/chunky world minecraft:overworld
/chunky center 0 0
/chunky radius 3000
/chunky start

```

* Use `/chunky progress` to check completion, or `/chunky pause` if you need to pause generation while players are online.
* You can repeat this with a smaller radius (e.g., `1500`) for `minecraft:the_nether` (**Incendium Legacy**) and `minecraft:the_end` (**Nullscape**).

---

## ⚡ Built-In Server Optimisations

**Visually Cinematic** already includes server-side performance mods out of the box — **Lithium**, **C2ME**, **ScalableLux**, **FerriteCore**, **ModernFix-mVUS**, **Async**, **Clumps**, and **Let Me Despawn** — so you do not need to add extra performance mods.

---

## 🔁 Updating Your Server

1. **Back up your `world/` folder** before making any changes.
2. Stop the server and delete the old `mods/` folder.
3. Install the updated `.mrpack` (or copy in the new server-compatible `mods/`).
4. Keep your existing `world/` folder and `server.properties`, then start the server.