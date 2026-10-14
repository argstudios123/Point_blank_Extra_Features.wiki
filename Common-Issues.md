# Common Issues

## `/pbextra reload` Does Not Reload Everything

The `/pbextra reload` command only reloads and re-registers Point Blank Extra Features' Ammo UI and Heat UI definitions.

Due to limitations in Vic's Point Blank's core functionality, certain changes to weapons and content packs cannot be applied through this command.

**Solution:** Restart Minecraft to apply changes that require reloading Point Blank's core features.

### Available Commands

- `/pbextra reload` — Reloads Ammo UI and Heat UI definitions without restarting the game.
- `/pbextra reload textures` — Reloads UI definitions and Minecraft resources.

**Note:** Neither command reloads all of Vic's Point Blank's core features. A full game restart may still be required.