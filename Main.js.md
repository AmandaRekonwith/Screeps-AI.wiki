Main.js has no functions of its own. It starts the Screeps processing loop.

    module.exports.loop = function ()

Currently instantiates the '[[BrainController|BrainController.js]]',
and runs the functions in the brain titled:

[[controllerBrain|BrainController.js]].processStimuli();
<br/>[[controllerBrain|BrainController.js]].takeAction();

Additionally, the main.js has rudimentary tower defense code in place to focus fire on the nearest hostile.

However, this will move to its own separate class with more complex logic in the near future.