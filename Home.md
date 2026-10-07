The purpose of this module is to generate animations by spawning particles and managing them over time. The particles are simple sprite textures computed by script. You can use or add some prefill templates for the emitter or customize it with a JSON input.

**This module doesn't need premade video files to work.**

The module contains several methods to generate particles:
* By chat message using /pfx prefix for prefill template ([Example](https://github.com/jdeon/foundryvtt-particles-fx/wiki/Call-by-chat-messages)).
* By script using API methods for more complex behavior ([Example](https://github.com/jdeon/foundryvtt-particles-fx/wiki/Call-by-script)).
* By manage pannel if you are GM. To open the manage panel you can do it in the settings, with `/pfx manage` or with `game.modules.get("particule-fx").api.emit.showManagerPanel()`

![Poison breath example](https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/pfx-poison-Animation.gif)

Wiki index:
* [Settings](https://github.com/jdeon/foundryvtt-particles-fx/wiki/Settings)
* [Particles FX methods](https://github.com/jdeon/foundryvtt-particles-fx/wiki/Particles-FX-methods)
  * [Call by chat messages](https://github.com/jdeon/foundryvtt-particles-fx/wiki/Call-by-chat-messages)
  * [Call by chat script](https://github.com/jdeon/foundryvtt-particles-fx/wiki/Call-by-script)
  * [Prefill template](https://github.com/jdeon/foundryvtt-particles-fx/wiki/Prefill-template)
    * [Customize your input](https://github.com/jdeon/foundryvtt-particles-fx/wiki/Customize-input-options)
      * [Advanced Options](https://github.com/jdeon/foundryvtt-particles-fx/wiki/Advanced-Option)
* [On measured template](https://github.com/jdeon/foundryvtt-particles-fx/wiki/Measured-template-source)