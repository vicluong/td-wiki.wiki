# maya_pipeline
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