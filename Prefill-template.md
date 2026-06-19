The method emitting particles can be called with a prefill template. There are two kinds of template **prefillMotionTemplate** and **prefillColorTemplate** which can be combined. You can add an input to override some attributes of the prefill template.
The order of the paramater is not important, for example ```particlesFx.sprayParticles('prefillMotionTemplate', 'prefillColorTemplate',  'prefillColorTemplateBis', {position: {x:100, y:'50_100'}})``` is the same as ```particlesFx.sprayParticles('prefillColorTemplate', {position: {x:100, y:'50_100'}}, 'prefillMotionTemplate')```

<br><img width="30%" src="https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/pfx-missile-curve-multitemplates.gif"><br>

*particlesFx.missileParticles({source :source.id, target: game.user.targets.ids, pathType:"CURVE"}, 'trail', 'death', 'ice', 'star', 'tor')*<br>
<br>

## Manage custom prefill template
You can add some custom prefill template (motion or color) using the methods : ```particlesFx.addCustomPrefillMotionTemplate(key, {Advanced options})``` or ```particlesFx.addCustomPrefillColorTemplate(key, {Advanced options})```
If a key is an same of an existing one it replace it.
You need a minimal role to add custom prefill template define in the setting.

You can also delete custom prefill template (motion or color) using the methods : ```particlesFx.removeCustomPrefillMotionTemplate(key)``` or ```particlesFx.removeCustomPrefillColorTemplate(key)```. 

You can retrieve the custom prefill template already added using the methods : ```particlesFx.getCustomPrefillMotionTemplate(key)``` or ```particlesFx.addCustomPrefillColorTemplate(key)```. If the key is not defined, it returns all the custom prefill template already created.

### Apis methods
All this methods can also be calls with the modules API 'game.modules.get("particule-fx").api' with the same parameters and behaviour:
* xxx.api.template.motion.add(xxx)
* xxx.api.template.color.add(xxx)
* xxx.api.template.motion.remove(xxx)
* xxx.api.template.color.remove(xxx)
* xxx.api.template.motion.get(xxx)
* xxx.api.template.color.get(xxx)

## Pre-exisiting prefill motion template :
**explosion (designed for spray)**
<br><img width="30%" src="https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/pfx-spray-explosion-Animation.gif"><br>

*particlesFx.sprayParticles('explosion', {source :tokenId} )*<br>
<br>

**breath (designed for spray)**
<br><img width="30%" src="https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/pfx-spray-breath-Animation.gif"><br>
*particlesFx.sprayParticles('breath', {source :token.id, target: target.id} )*<br>
<br>

**ray (designed for spray)**
<br><img width="30%" src="https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/pfx-spray-ray-Animation.gif"><br>
*particlesFx.sprayParticles('ray', {source :token.id, target: target.id} )*<br>
<br>

**sonar (designed for spray)**
<br><img width="30%" src="https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/pfx-spray-sonar-Animation.gif"><br>
*particlesFx.sprayParticles('sonar', {source :token.id} )*<br>
<br>

**flash(designed for spray or gravitate)**
<br><img width="30%" src="https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/pfx-spray-flash-Animation.gif"><br>
*particlesFx.sprayParticles('flash', {source :token.id} )*<br>
<br>

**trail (designed for missile)**
<br><img width="30%" src="https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/pfx-missile-trail-Animation.gif"><br>
*particlesFx.missileParticles('trail', {source :token.id, target: target.id} )*<br>
<br>

**wave (designed for missile)**
<br><img width="30%" src="https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/pfx-missile-wave-Animation.gif"><br>
*particlesFx.missileParticles('wave', {source :token.id, target: target.id} )*<br>
<br>

**grow (designed for missile)**
<br><img width="30%" src="https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/pfx-missile-grow-Animation.gif"><br>
*particlesFx.missileParticles('grow', {source :token.id, target: target.id} )*<br>
<br>

**vortex (designed for gravitate)**
<br><img width="30%" src="https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/pfx-gravitate-vortex-Animation.gif"><br>
*particlesFx.gravitateParticles('vortex', {source :tokenId} )*<br>
<br>

**aura (designed for gravitate)**
<br><img width="30%" src="https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/pfx-gravitate-aura-Animation.gif"><br>
*particlesFx.gravitateParticles('aura', {source :tokenId} )*<br>
<br>

**satellite (designed for gravitate)**
<br><img width="30%" src="https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/pfx-gravitate-satellite-Animation.gif"><br>
*particlesFx.gravitateParticles('satellite', {source :tokenId} )*<br>
<br>

**slash (designed for gravitate)**
<br><img width="30%" src="https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/pfx-gravitate-slash-Animation.gif"><br>
*particlesFx.gravitateParticles('slash', {source :tokenId} )*<br>
<br>

**atom (designed for gravitate)**
<br><img width="30%" src="https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/pfx-gravitate-atom-Animation.gif"><br>
*particlesFx.gravitateParticles('atom', {source :tokenId} )*<br>
With and without elevation activate<br>
<br>


## Pre-existing prefill color template :
**ice**
<br><img width="30%" src="https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/pfx-color-ice-Animation.gif"><br>
*particlesFx.sprayParticles('breath', 'ice' )*<br>
<br>

**fire**
<br><img width="30%" src="https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/pfx-color-fire-Animation.gif"><br>
*particlesFx.sprayParticles('breath', 'fire' )*<br>
<br>

**light**
<br><img width="30%" src="https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/pfx-color-light-Animation.gif"><br>
*particlesFx.sprayParticles('breath', 'light' )*<br>
<br>

**death**
<br><img width="30%" src="https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/pfx-color-death-Animation.gif"><br>
*particlesFx.sprayParticles('breath', 'death' )*<br>
<br>

**poison**
<br><img width="30%" src="https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/pfx-color-poison-Animation.gif"><br>
*particlesFx.sprayParticles('breath', 'poison' )*<br>
<br>

**silver**
<br><img width="30%" src="https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/pfx-color-silver-Animation.gif"><br>
*particlesFx.sprayParticles('breath', 'silver' )*<br>
<br>

**cyber**
<br><img width="30%" src="https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/pfx-color-cyber-Animation.gif"><br>
*particlesFx.sprayParticles('breath', 'cyber' )*<br>
<br>

**charm**
<br><img width="30%" src="https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/pfx-color-charm-Animation.gif"><br>
*particlesFx.sprayParticles('breath', 'charm' )*<br>
<br>