1. Install [pma-voice](https://github.com/AvarianKnight/pma-voice)
2. To install `pma-voice` copy the folder into your `resource` folder
3. Open your `server.cfg` and add these lines:
```
ensure pma-voice
setr voice_useNativeAudio 1
setr voice_enableUi	0
setr voice_defaultCycle "Z" 	#You can change this setting how you like.*
setr voice_enableRadios 1
setr voice_enablePhones 1
setr voice_enableSubmix 1
setr voice_enableRadioAnim 1
setr voice_defaultRadio "MOUSE_EXTRABTN2" 	#You can change this setting how you like.*
setr voice_useSendingRangeOnly 1
```
* You can find a list of valid kays [in the Cfx docs](https://docs.fivem.net/docs/game-references/input-mapper-parameter-ids/keyboard/).
4. Download the latest cosmo_hud and install it
5. You're set!