1. Install [mumble-voip](https://github.com/FrazzIe/mumble-voip-fivem)
2. Go to `mumble-voip/client.lua` and search for `playerData.mode = voiceMode` around line 803
3. Under this assignment add this code:
```
exports['cosmo_hud']:Voicelevel(voiceMode)
```
4. You're set!