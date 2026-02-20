Official USD(View) documentation
https://openusd.org/release/index.html 

OpenUSD Github
https://github.com/PixarAnimationStudios/OpenUSD 

Remedy Entertainment Github Guidebook
https://remedy-entertainment.github.io/USDBook/index.html 
### Create Stage with New Layer
```python
import mayaUsd_createStageWithNewLayer; 

mayaUsd_createStageWithNewLayer.createStageWithNewLayer()
```
OR
```python
import maya.cmds as cmds

proxyShape = cmds.createNode('mayaUsdProxyShape')
```