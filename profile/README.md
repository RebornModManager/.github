## Reborn Mod Manager
 
Community mods for **Heroes of Newerth: Reborn**: hero skins, teleport and kill effects, map tweaks and UI improvements, packaged so Reborn Mod Manager can browse, install and update them for you.
 
> Reborn Mod Manager is a community project. It isn't affiliated with or endorsed by Garena Online.
 
### 📦 Mod catalogs
 
| Repository | What's inside |
|---|---|
| [**heroes**](https://github.com/RebornModManager/heroes) | Hero skin mods |
| [**other**](https://github.com/RebornModManager/other) | Teleport effects, kill effects, world tweaks (tree stumps, tiny trees, tower range rings) and UI mods (Rune Plus, Plinko animation skip) |
 
Each catalog repo keeps a `catalog.json` that lists every mod with its name, category, group, download URL, size and SHA-256 checksum. The mod zips and HTML previews are published as assets of the [`mods`](https://github.com/RebornModManager/heroes/releases/tag/mods) and [`previews`](https://github.com/RebornModManager/heroes/releases/tag/previews) releases, so the repos stay light and every download can be verified.
 
### 🛠️ How a mod is described
 
Every mod has its own folder under `mods/` with a PowerShell data file (`.psd1`) and an `icon.dds`:
 
```powershell
@{
    Name        = 'Thunderbringer - Raijin'
    Description = 'Hero skin mod.'
    Category    = 'Hero'
    Group       = 'thunderbringer/base'
    Added       = '2026-11-13'
}
```
 
`Group` ties alternative skins for the same hero together, so only one is active at a time.
 
### 🤝 Contributing
 
Contributions are welcome:
 
- **Report a broken mod.** Open an issue in [heroes](https://github.com/RebornModManager/heroes/issues) or [other](https://github.com/RebornModManager/other/issues) with the mod name and what goes wrong in game.
- **Suggest a new mod.** Open an issue describing it and include screenshots if you can.
 
