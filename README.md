# Advanced Stones
 
Stones fall from the sky for players to mine together, and the rewards are split by how much each player mined.
 
A Minecraft plugin for **Paper 26.x**. No resource pack or client mod needed.
 
![A level 10 Treasure Stone falling](1-dusen-tas.png)
 
## Features
 
- **Four stone types**: War, Health, Treasure and Wisdom, each with its own look, trail and rewards
- **Ten levels**: higher levels are bigger, take longer to mine and give better rewards
- **Team mining**: rewards are split by each player's share, and the top breaker gets the most valuable piece
- **Guardians** from level 5, up to a Warden at level 10
- **In-game reward editor**: drag items from your inventory to set the rewards of any type and level
- **Admin menu**: drop a stone, switch stones on or off, manage pending rewards
- **Safe for your world**: every changed block is recorded and put back, even after a crash
- **English and Turkish**, chosen from each player's client language
 
![A level 10 Wisdom Stone and its guardians](2-bilgelik-10-bekciler.png)
 
## Installation
 
1. Download the latest `AdvancedStones` jar from [Releases](../../releases/latest).
2. Put it in your server's `plugins` folder and restart the server.
3. Stones are **off** on first install. Turn them on with `/stone admin on`.
4. To see one right away, use `/stone admin now`.
 
## Requirements
 
- Paper 26.x (tested on 26.3). Not for Spigot or Folia.
- Java 25
 
Optional: Vault or VaultUnlocked (money rewards), Towny, WorldGuard, GriefPrevention, Lands (stones avoid protected land).
 
## Commands
 
| Command | What it does | Permission |
|---|---|---|
| `/stone` | Shows the current stone | `advancedstones.player` |
| `/stone reward` | Opens your reward menu | `advancedstones.player` |
| `/stone top` | Top 10 stone breakers | `advancedstones.player` |
| `/stone admin` | Opens the admin menu | `advancedstones.admin` |
 
![Admin menu](3-yonetim-menusu.png)
![Reward editor](4-odul-duzenleyici.png)
 
## Development
 
Designed and directed by **shatt3r**. The code was written with the help of AI (Claude).
 
Found a bug or have an idea? Open an [issue](../../issues).
 
## License
 
Copyright (c) 2026 shatt3r. All rights reserved.
 
You may download this plugin and use it on your own server for free. You may not re-upload it, sell it or publish it as your own work.
 
