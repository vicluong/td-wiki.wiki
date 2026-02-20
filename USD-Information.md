# Documentation and Information
Official USD(View) documentation
https://openusd.org/release/index.html 

OpenUSD Github
https://github.com/PixarAnimationStudios/OpenUSD 

Remedy Entertainment Github Guidebook
https://remedy-entertainment.github.io/USDBook/index.html 

<img  width="720" height="500" alt="image" src="https://github.com/user-attachments/assets/024f06e8-f321-40c0-befe-9b20f7603248" />

# Useful Maya Commands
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
### Create a new USDA file
```python
from pxr import Usd, UsdGeom

# Create a new stage
stage = Usd.Stage.CreateNew('F:\Maya Projects\Learning USD\Hello.usda')

# Define a transformation primitive (container)
xformPrim = UsdGeom.Xform.Define(stage, '/hello')

# Define a sphere primitive under the xform
spherePrim = UsdGeom.Sphere.Define(stage, '/hello/world')

# Save the stage
stage.GetRootLayer().Save()
```
### Importing a file
```python
import maya.cmds as cmds

cmds.mayaUSDImport(file="F:\Maya Projects\Learning USD\Kitchen_set\Kitchen_set.usd")
```
### Exporting a file
### Add an object to the stage
### Import a specific object and place it in the stage
### Replace an object's attributes
### Check whether or not a file is empty / missing
