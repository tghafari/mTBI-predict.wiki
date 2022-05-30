# 1.1 What are triggers?
Here we have two different types of triggers:
1. Triggers that LPT port sends to the MEG PC.
``` 
timepoint = send_trigger(cfgTrigger, cfgExp, code)
```

2. Triggers that STIM PC sends to the eyelink PC.
``` 
Eyelink('Message', sprintf('code: %s', num2str(code)))
```

# 1.2 Why should I send triggers?
Our ultimate goal is to have a trigger file along with both our .fif (MEG) and .edf (eyelink) file to contain all the information we would need further during analysis. In this case we might not need to save a logfile anymore, but just to be on the safe side, we are still creating/saving a logfile.

# 1.3 What do triggers show?
Triggers are sent with each and every event that happens during the task. They are sent successively, such that the first few show the beginning of the task, then the events during the task and finally they show when the task is finished. 