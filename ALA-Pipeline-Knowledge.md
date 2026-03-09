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