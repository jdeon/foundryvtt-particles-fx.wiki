_**Since v2.1.0**_

The attribute advanced exists in the input to handle advance behaviour

## Variables

```advanced.variables```
You can add variables inside with the name of your choice with a value using a default pattern or a function (only using operators, Math object and condition).

```js
  [...]
  "advanced" : {
    "variables" : {
      "a" : "5_10",
      "c" : ({a, d}) => Math.cos(a) * 2,
    }
  }
``` 

These variables will be compute at the particles generation and be propagate in all input with the name of the input inside {{}} to link the value between multiple input.


```js
game.modules.get("particule-fx").api.emit.spray({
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

### Timed focus input
For function variables the following input is reserved and if used the variables will be computed at each frame (for this reason, it could slow the time on the frame) : 
* "dt" : /Delta time with last frame
* "lt": Lifetime (time of existence in millisecond)
* "tp : Percentage of living time (0 at creation and 1 at death)

#### Examples
This behavior could be used to use another than linear change : 
![Square root velocity](https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/pfx-root-velocity.gif?raw=true)
```
game.modules.get("particule-fx").api.emit.spray('breath','fire',{
    source :source.id, 
    target: targetId , 
    particleVelocityStart : "{{a}}",
    advanced: {
        variables : {
            a : ({tp}) => 500* (1-Math.pow(tp, 1/3)),
        }
    }
})
```

To change the behavior during the lifetime : 
![Particles with time behavior](https://raw.githubusercontent.com/jdeon/foundryvtt-particles-fx/main/doc/pfx-timed-behavior.gif?raw=true)
```
game.modules.get("particule-fx").api.emit.spray('breath',{
    source :source.id, 
    target: targetId , 
    particleAngleStart: "{{realAngle}}",
    particleVelocityEnd: "{{v}}",
    spawningFrequence: 5,
    advanced: {
        variables : {
            realAngle : ({startAngle, tp}) => {
              if(tp < 1/4) return startAngle * 4 * tp
              return startAngle * 24 * (tp - 1/4)
            },
            startAngle : [-30,-15,'-5_5',15,30],
            endVelocity : '10%_25%',
            v : ({realAngle , endVelocity }) => endVelocity  + Math.abs(realAngle)/2,
        }
    }
})
```

### Known issue
#### Decimal number
For now, the dot is forbidden in function variable (except in "Math.") so decimal number is not possible. You need to either store the number in a non-function variable and use it as parameter or use a fration version (4.21 become 421/100).
