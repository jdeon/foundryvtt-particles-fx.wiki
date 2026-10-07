You call some methods using the prefix "/pfx" in a chat message.
It adds a message response in the chat with id of the generated (or deleted) emission.



Here is the list of all the commands (except the prefix and the first word, all the following words is optional commands) :
* /pfx stopAll --instant
* /pfx stopById id --instant
* /pfx stopWorkflow id --instant --all
* /pfx pause id --all --resume
* /pfx spray prefillMotionTemplates prefillColorTemplates particleShapes --multiple
* /pfx gravitate prefillMotionTemplates prefillColorTemplates particleShapes --multiple
* /pfx missile prefillMotionTemplate prefillColorTemplate particleShape --multiple --curve
* /pfx query id            (since 2.7.0)
* /pfx duplicate id        (since 2.7.0)
* /pfx manage     (since 2.7.0)
* /pfx help


```/pfx spray ray death ice```

> The parameters "prefillXXXTemplates" are optional, if it is not given, we are using the default prefill. You can choose multiple templates (to mix color for example)<br>
> The parameter "particleShapes" is optional, it must be circle (default), diamond, tor or star. You can choose multiples shapes [More details](https://github.com/jdeon/foundryvtt-particles-fx/wiki/Customize-input-options#particle-shape)<br>Y
> The parameter "--instant" is optional, if used, on stop a command, to not have to wait the end of the particles lifetime.
> "--multiple" allow you to generate an emission for each target
> All command can have the option "--help" to know all possible parameter.