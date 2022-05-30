Below you can find how each event is associated with each trigger:

## MEG Triggers with their corresponding STIM channels

| code | StIM channel | Event              |
|------|--------------|--------------------|
| 0    | Reset        | Reset/End          |
| 1    | STI001       | trial start        |
| 2    | STI002       | Cue to right       |
| 4    | STI003       | Cue to left        |
| 8    | STI004       | Right button press |
| 16   | STI005       | Left button press  |
| 32   | STI006       | --                 |
| 64   | STI007       | --                 |
| 128  | STI008       | --                 |
| 256  | STI009       | --                 |


## Eyelink Triggers with their messages




* IMPORTANT: since the LPT port does not reset to 0 after each trigger, we should make sure to reset the port after each trigger.
* IMPORTANT: All stimuli should be interspaced by 50ms.
