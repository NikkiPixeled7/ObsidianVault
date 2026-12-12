# Tech Stack
Built in **Roblox Studio**, in the place **Planet Wars** (placeId 128822058528394).

- 2D game drawn on screen: no avatar (`CharacterAutoLoads = false`). The playfield is one **EditableImage** framebuffer that fills the whole screen with pixelated resampling. Its size depends on the screen: 240 px tall and up to 560 wide on PC (landscape), 180 px wide and up to 400 tall on phones (portrait). App.layout() picks it; World reads Data.W/Data.H when a run starts.
- Needs **Experience Settings → Security → Allow Mesh / Image APIs** turned on.
- Menus and HUD are real GUI objects using the Arcade font. Menus sit on a 360×640 portrait stage scaled with UIScale and centred; the in-game HUD is pinned to the screen edges (HudRoot).
- Saves: server Script → DataStore, key `User_<UserId>`. The client sends its save through a RemoteEvent and the server sanitises it.

## Where things are
| Path | What |
|---|---|
| `ReplicatedStorage.PlanetDefense.Data` | turrets, skins, formulas, save sanitising |
| `ReplicatedStorage.PlanetDefense.Raster` | pixel framebuffer: lines, circles, rotated sprites |
| `ReplicatedStorage.PlanetDefense.Sprites` | pixel-art maps, planets, generated boss ships |
| `ReplicatedStorage.PlanetDefense.World` | gameplay simulation and drawing |
| `ReplicatedStorage.PlanetDefense.UI` | title, hangar, HUD, pause, game over, victory |
| `StarterPlayerScripts.PlanetDefenseClient` | game loop and input |
| `ServerScriptService.PlanetDefenseServer` | DataStore load/save |

Related: [[Art & Audio]], [[Roadmap]]
