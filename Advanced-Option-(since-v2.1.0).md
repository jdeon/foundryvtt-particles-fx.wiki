The attribute advanced exist in the input to handle advance behaviour

## Variables

```advanced.variables```
You can add variables inside with the name of your choice with a value using a default pattern or be function (only using operators, Math object and condition)

```js
  [...]
  "advanced" : {
    "variables" : {
      "a" : "5_10",
      "c" : ({a, d}) => Math.cos(a) * 2,
    }
  }
``` 

This variables will be compute at the particles generation and be propagate in all input with the name of the input inside {{}} to link the value between multiple input.


```js
particuleEmitter.sprayParticules({
    source :source.id, 
    target: targetId , 
    particleVelocityStart : "{{b}}",
    particleAngleStart : "{{a}}",
    particleSizeStart : "{{d}}%",
    advanced: {
        variables : {
            a : "1_360",
            b : ({c}) => (c+1) * 100,
            c : ({a, d}) => Math.cos(a),
            d : ({a}) => a/10 +5,
        }
    }
})
``` 