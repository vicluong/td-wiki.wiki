# Tank & Turret
## Tank


## Turret
- In-house asset resolving plugins and libraries. Allows us to use tank URIs to resolve assets on pipe.


# Organisation
Sequence -> Shot -> Step -> Task

E.g. lib01 -> lib01_010 -> animation -> animation

Asset Type -> Asset -> Step -> Task

E.g. prop -> propTest07 -> model -> model

# Tractor Render Farm
## Running things locally
To run things locally, use the name of my computer as the service key. (E.g. ocelot for service key)
### Houdini
To render locally:
- In alatractorscheduler node
- In job parms tab
- Change service key expression from Houdini to ocelot

# maya_pipeline
ALA Pipeline Example  
https://tdvault.jonahnewton.com.au/Maya/MayaUSDOverrides/README/

1. userSetUp.py
```python
cmds.evalDeferred(maya_pipeline.maya_startup.run)
```
leads into  
2. maya_startup.py
- (In Order)
- Callbacks
- ALA Hotkeys
- Playblast Options
- Animation Settings
- USD Options
- Unload Plugins
- Load Plugins
- Load Shelves
# shotgunEvents
## Plugins
https://developers.shotgridsoftware.com/python-api/reference.html#event-based-triggers

Plugins placed in the correct folder will be called

registerCallbacks() registers the callbacks

matchEvents determines what events will trigger the callback

E.g. 
```python
def registerCallbacks(reg):
    # This plugin will run if one of the following event are detected:
    # 1. Task modified in a published file
    # This allows us to grab information about the task from the returned event.
    matchEvents = {
        'Shotgun_PublishedFile_Change': ['task']
    }
    
    reg.registerCallback(SCRIPT_NAME, SCRIPT_KEY, onAssetUpdate, matchEvents, None)
```

# Tank
<img width="904" height="1167" alt="image" src="https://github.com/user-attachments/assets/56876678-0afd-4b51-81a7-dc55ed17e75b" />
<img width="906" height="464" alt="image" src="https://github.com/user-attachments/assets/82d5e7ef-1f99-4322-a7a9-53838d8f28e0" />
