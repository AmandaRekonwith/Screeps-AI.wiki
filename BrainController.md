# BrainController.js
The job of this class is two-fold:
1. Properly handle the memory objects required for the rest of the AI to run properly (processStimuli).
2. Begin the process of directing the game's creeps (takeAction)

# Logic
The brain is directed by [[main.js|main.js]] to processStimuli and then takeAction.

Process stimuli consists of three parts
1. Deleting existing memory elements that may have changed <br/> (brainwash -> deleteALLMemoryOnFirstRun).
2. Instantiating the required memory elements for the rest of the AI to run properly (initializeMemory).
3. 'Scanning' the elements of the game into memory objects (done by calling the [[GameController|GameController]].[[scanRooms|GameController.scanRooms]])

1. Initialize the memory objects needed for the rest of the AI to run properly.
-- This is done by the function 'processStimuli' which then  (a process titled brainWash)


## BrainController.js contains the following functions:

### These are accessible to outside calls (see [[main.js|main.js]]):
<br/>processStimuli: function ()
<br/>takeAction: function ()

### These are for internal use only:
<br/>initializeMemory: function()
<br/>brainWash: function ()
<br/>deleteALLMemoryOnFirstRun: function()