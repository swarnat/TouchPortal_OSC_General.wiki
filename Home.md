## Add your own action

1. Define your action within entry.tp of your operation system (See here: https://www.touch-portal.com/api/index.php?section=structure)
2. Add a <actionname>.js file within src/actions with same name, like define action. This file is executed, when someone presses the defined button

## Define handling incoming Messages

Within folder "**src/receiver**" you can define messages, which will processed by a function you provide. Files from this folder a read automatically.    
When your receiver support /subscribe messages, then you can use a high level function to handle such subscribtions, which will automatically renewed every 10 seconds:

```javascript
const OSCClient = require("./../lib/OSCClient");
const TPClient = require("../helper/TPClient");

var lastValue = null;

OSCClient.subscribe('unique-subscribe-id', '/presentation/page', (package) => {
    if(lastValue !== package.args[0].value) {
        lastValue = package.args[0].value;

        TPClient.stateUpdate('state_name', package.args[0].value);
    }
}, 5);
```

This will forward the value you get to a Touch-Portal state.  
The **unique-subscribe-id** make sure, that your handler is not registered twice.  
As alternative you can define your handler on a lower level:

```
const OSCClient = require("./../lib/OSCClient");

OSCClient.on('unique-subscribe-id', 'osc-address', (package) => {
	// do something with package
});
```

This function will be called for all packages, which are receiver for the defined osc-address. This OSC address can be a regular expressioin to also catch variable addresses.  
  
As example, you can look at these files: https://github.com/swarnat/TouchPortal_OSC_Songbeamer/tree/main/src/receiver