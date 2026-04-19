_**Since v2.4.0**_

Workflows allow particle effects to trigger additional emissions based on lifecycle events.
They provide a way to chain particle behaviors dynamically, without manually orchestrating multiple API calls.

## Next property definition

A workflow is defined through the *next* property of a particle template.

`next` contain an array of object with the following attributes :
* type: what [trigger](https://github.com/jdeon/foundryvtt-particles-fx/wiki/Particle%27s-workflow/trigger-types) should activate emmission
* particleInputs : Array of [data](https://github.com/jdeon/foundryvtt-particles-fx/wiki/Particle%27s-workflow/particle-inputs) defining the wanted emitter
* delay : an optional delay before execution in second

Workflows are automatically handled by the system and do not require manual management once defined.

### Trigger Types

Workflows are executed at specific moments during the lifecycle of an emission or a particle. It's define in the `type` property.

Available trigger types are:

* atEmissionStart
* atParticleStart
* atEmissionEnd
* atParticleEnd

Each workflow is only triggered when its corresponding event occurs.

### Particle inputs 

This define the caracteristics of the following emission. It's an array containing one of : 
* chat command (without /pfx) ```"spray fire breath"```
* array of prefill template definition and/or customisation ```["spray", "fire", "breath", {"target": "abcde"}]```

If you only give the customization object, don't forget to define the type between "Spraying", "Missile" and "Graviting". If no type is provided, the system defaults to a spray emission.

## How it works

1. When the type of event is trigger it save the position of the source of the emmission or the particle (depending of the type of event).
2. The system waits for the optional delay. If emitter or particle still exist, position is update.
3. Each particleInput generates a new emitter
4. If not given, the source property is fill with the last position. And the target with the current traget.
5. Emitters are tracked until completion

Workflows can recursively trigger other workflows, if the next property is also defined in the parent particleInputs.

## Generated emitter ID

Emitter create by workflow inherite of the source emitter id. 
To ensure uniqueness and traceability, each workflow generates its own emitter IDs based on:

* the source emitter
* the number of previous emitter
* the trigger type
* the workflow index
* the particle (if applicable)
* the index of the particleInput handled

=> ```{orginalEmitterId}-step{nestedNextNumber}-{minimizeWorkflowType}{worflowTriggerIndex}(-particleId)-{particleInputIndex}```

Workflows are internally tracked and automatically cleaned up.

## Break a workflow

Stopping a emitter will destroy all his child emitter and block new emitter creation.

But if you want to only disabled child emitter without destroying the parent, you can use :
* Chat commands => /pfx stopWorkflow id --all --instant
* api => game.modules.get("particule-fx").api.emit.stopWorkflow( isImmediate, all )

The attribute all is to affect all workflow at once. In this case the `id` don't matter. Attribute instant/isImmediate remove all current particle link to the child emitter.

## Example

| Firework | Rayball |
| :--------------- |:---------------|
| <img width="50%" src="https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/Workfow-emission-firework.gif?raw=true"> | <img width="50%" src="https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/Workfow-emission-rayball.gif?raw=true"> |
| <pre>{<br> source:source.id,<br> spawningFrequence: 1, <br> maxParticles: 20, <br> emissionDuration: 2500, <br> particleLifetime: [500, 750], <br> particleVelocityStart: '500%', <br> particleVelocityEnd: '100%', <br> next: [{ <br>  delay: 1, <br>  type: "atParticleEnd", <br>  particleInputs: [<br>   [<br>    "spray", <br>    "explosion",<br>    { maxParticles: 20, particleVelocityStart: "50%", particleLifetime:250 }<br>   ] <br>  ] <br> }] <br>}</pre> | <pre>{<br> source:source.id,<br> spawningFrequence: 3,<br> maxParticles: 1000,<br> emissionDuration: 1000,<br> particleLifetime: [1000, 1500],<br> particleVelocityStart: 150, <br> particleVelocityEnd: 50,<br> particleAngleStart: '0_360',<br> particleRadiusStart: '100%',<br> particleRadiusEnd: '25%',<br> particleSizeStart: 10,<br> particleSizeEnd: '1_10',<br> alphaStart: 1,<br> alphaEnd: 0,<br> next: [{<br>  delay: 1,<br>  type: "atEmissionEnd",<br>  particleInputs: [<br>   {<br>    source: source.id,<br>    target: mainTargetID,<br>    type: "Missile",<br>    particleColorStart: [{x:250, y:250, z:50}, {x:'100_150', y:'200_225', z:250}],<br>    particleColorEnd: [{x:250, y:'50_100', z:0}, {x:'150_220', y:'220_250', z:250}],<br>    subParticles: {<br>     type: "Graviting",<br>     particleLifetime: 2000,<br>     particleAngleStart: '0_360',<br>     particleRadiusStart: '10%',<br>     particleRadiusEnd: '50%',<br>    },<br>    next:[{<br>     type: "atEmissionEnd",<br>     particleInputs: secondaryTargetID.map((targetId) =>[{<br>     source:mainTargetID,<br>     target: targetId,<br>     type: "Spraying",<br>     emissionDuration: 1000,<br>     next:[{<br>      type: "atEmissionStart",<br>      delay: 1,<br>      particleInputs: [[<br>       { source:targetId, type: "Spraying" },<br>       "explosion",<br>       "charm"<br>      ]]<br>     }]  <br>    },<br>   'ray',<br>   'light'<br>   ])<br>  }]<br> }]<br> }]<br>}</pre> |
