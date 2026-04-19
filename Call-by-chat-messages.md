You call some methods using the prefix "/pfx" in a chat message.
It adds a message response in the chat with id of the generated (or deleted) emission.



Here is the list of all the commands (except the prefix and the first word, all the following words is optional commands) :
* /pfx stopAll --instant
* /pfx stopById id --instant
* /pfx spray prefillMotionTemplate prefillColorTemplate particleShape
* /pfx gravitate prefillMotionTemplate prefillColorTemplate particleShape
* /pfx missile prefillMotionTemplate prefillColorTemplate particleShape
* /pfx help

```/pfx spray ray death```

> The parameters "prefillXXXTemplate" are optional, if it is not given, we are using the default prefill. <br>
> The parameter "particleShape" is optional, it must be circle (default), diamond, tor or star.  [More details](https://github.com/jdeon/foundryvtt-particles-fx/wiki/Customize-input-options#particle-shape)<br>
> The parameter "--instant" is optional, if used, on stop a command, to not have to wait the end of the particles lifetime. 