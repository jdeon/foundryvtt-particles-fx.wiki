## module APIs

You can access to the module's APIs with the script ```game.modules.get("particule-fx").api```. 

* To emit spray particles, you need to use a macro to call the method ```xxx.api.emit.spray(prefillMotionTemplateName, prefillColorTemplate, customInput)``` 
* To emit graviting particles, you need to use a macro to call the method ```xxx.api.emit.gravit(prefillMotionTemplateName, prefillColorTemplate, customInput)``` 
* To emit missile particles, you need to use a macro to call the method ```xxx.api.emit.missile(prefillMotionTemplateName, prefillColorTemplate, customInput)```.  Advanced options has the same input as Spray particles with a nested object ```subParticles``` containing another input (spray or graviting) and type (equals to "Spraying" or "Graviting").
* Write a message to describe the emitter and a button to stop it ```xxx.api.emit.writeMessage(emitterId, isVerbal)```. isVerbal parameter also write advanced input in the message
* To stop all emissions, you need to use a macro to call the method ```xxx.api.emit.stopAll(isInstantDelete)```.  instantDelete is a boolean parameter, if true, it delete all particles already emitted, false to stop only the emission (living particles are not killed).
* To stop a specific emission, you need to use a macro to call the method ```xxx.api.emit.stop(id)```. Id is a number or a string :
  * id of the emission (returned by the method)
  * 'l' or 'last' for newest emission
  * 'f' or 'first' for oldest emission

> **Example**
> To emit a missile particles with graviting sub particles that forming a trail 
> ```game.modules.get("particule-fx").api.missile({source : {x:200, y:250} , target: token.id, subParticles : { type: "Graviting", particleLifetime: 1000, onlyEmitterFollow : true, particleAngleStart: '0_360'}})```

## particlesFx windows object

All this methods can also be called with the object inside the window element 'particlesFx' with the same parameters and behaviour:
* particlesFx.sprayParticles(XXX)
* particlesFx.gravitateParticles(XXX)
* particlesFx.missileParticles(XXX)
* particlesFx.writeMessageForEmissionById(XXX)
* particlesFx.stopAllEmission(XXX)
* particlesFx.stopEmissionById(XXX)