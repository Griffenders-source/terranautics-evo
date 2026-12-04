# Terranautics evo

A cozy vanilla+ modpack for Minecraft 1.21.1 (NeoForge): lots of decoration, animations and immersion, new dimensions to explore, and 471 quests in 7 languages.

[Download on CurseForge](https://www.curseforge.com/minecraft/modpacks/terranautics-evo) · [Report a bug](https://github.com/Griffenders-source/terranautics-evo/issues/new/choose)

---

## Installing

**Client**
1. Install the pack from the CurseForge app.
2. Give it **8 to 12 GB of RAM**: CurseForge app > Settings > Minecraft > Java Settings > Allocated Memory.
3. The first launch takes a while (a few minutes). That's normal, later launches are faster.

**Server**
1. Download the server pack from the **Files** tab on CurseForge (the file ending in `-server.zip`).
2. Install **Java 21** (for example [Eclipse Temurin 21](https://adoptium.net/)).
3. Read the [Minecraft EULA](https://aka.ms/MinecraftEULA) and set `eula=true` in `eula.txt`.
4. Run `start.bat` (Windows) or `./start.sh` (Linux/macOS, `chmod +x start.sh` first). The first launch installs NeoForge by itself.
5. Memory is set in `user_jvm_args.txt` (`-Xmx9G` by default, 8 to 10 GB is fine for a few players).
6. Open port **25565 (TCP)** on your router so your friends can join.

Players need the **exact same pack version** as the server.

---

## FAQ

**The game is slow to start.**
With 450+ mods, the first launch can take several minutes. Don't close it if it looks frozen on the loading screen.

**The game stutters at the beginning of a world.**
The world is being generated around you. It calms down after a few minutes. On a server, pre-generating the world helps a lot: Chunky is included (`/chunky radius 2500` then `/chunky start`).

**Can I use shaders?**
Yes, Iris is included. Shaders are optional and need a good graphics card. Complementary Reimagined or BSL work well.

**How do I play in French?**
Set your game language to French. The quest book switches by itself, and a French resource pack for the mods is included and turned on by default.

**Some keys do nothing / two actions on the same key.**
Some mods share the same default keys. Check Options > Controls > Key Binds, conflicts are shown in red.

**Can I add or remove mods?**
Yes, but bug reports with a modified pack are harder to look into. Please mention it if you report something.

**Can I use the pack on my server or in a video?**
Yes, go ahead.

---

## Reporting a bug

Use the [bug report form](https://github.com/Griffenders-source/terranautics-evo/issues/new/choose). English or French, both are fine.

If the game crashed, attach the file from the `crash-reports` folder. Otherwise `logs/latest.log` helps too.
To find these folders: in the CurseForge app, right-click the modpack > **Open Folder**.

Please check the [existing issues](https://github.com/Griffenders-source/terranautics-evo/issues) first, someone may have already reported it.

---

## Changelogs

The changelog of each version is on the [CurseForge Files tab](https://www.curseforge.com/minecraft/modpacks/terranautics-evo/files).

---

*Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.*
