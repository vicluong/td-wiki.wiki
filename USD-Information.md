# Documentation and Information
Official USD(View) documentation
https://openusd.org/release/index.html 

OpenUSD Github
https://github.com/PixarAnimationStudios/OpenUSD 

Remedy Entertainment Github Guidebook
https://remedy-entertainment.github.io/USDBook/index.html 

<img  width="720" height="500" alt="image" src="https://github.com/user-attachments/assets/024f06e8-f321-40c0-befe-9b20f7603248" />

Spacing   
  
  
| Class Name                     | Example Real Cmd Name    | Purpose                                |
| ------------------------------ | ------------------------ | -------------------------------------- |
| MayaUSDImportCommand           | mayaUSDImport            | Command to import from a USD file      |
| MayaUSDExportCommand           | mayaUSDExport            | Command to export into a USD file      |
| MayaUSDListShadingModesCommand | mayaUSDListShadingModes  | Command to get available shading modes |
| EditTargetCommand              | mayaUsdEditTarget        | Command to set or get the edit target  |
| LayerEditorCommand             | mayaUsdLayerEditor       | Manipulate layers                      |
| LayerEditorWindowCommand       | mayaUsdLayerEditorWindow | Open or manipulate the layer window    |
| SchemaCommand                  | mayaUsdSchema            | Manipulate prim schemas                |

https://github.com/Autodesk/maya-usd/blob/dev/lib/mayaUsd/commands/Readme.md

USD API
https://openusd.org/release/api/class_usd_references.html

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
## Getting a stage reference
BEST
```python
for base_prim in cmds.ls(type="mayaUsdProxyShape"):
    stage = mayaUsdUfe.getStage(cmds.ls(base_prim, long=True)[0])
```
OR
If prim is already known  
Interchangeable with first one
```python
for base_prim in cmds.ls(type="mayaUsdProxyShapeBase"):
    stage = mayaUsd.lib.GetPrim(base_prim).GetStage()
```
OR
If loading stage only
```python
base_prims = cmds.ls(type="mayaUsdProxyShapeBase")

for base_prim in base_prims:
    base_path = cmds.getAttr(base_prim + ".filePath")
    stage = Usd.Stage.Open(base_path)
```

## Prim-related commands
```python
from pxr import Usd, UsdGeom

# Create a new USD file and create a sphere prim
stage = Usd.Stage.CreateNew('F:\Maya Projects\Learning USD\HelloWorldRedux.usd')
xform = stage.DefinePrim('/hello', 'Xform')
sphere = stage.DefinePrim('/hello/world', 'Sphere')
stage.GetRootLayer().Save()

# Get prim at given path
xform = stage.GetPrimAtPath('/hello')
sphere = stage.GetPrimAtPath('/hello/world')

# Print the list of properties of the provided prim
print(xform.GetPropertyNames())
print(sphere.GetPropertyNames())
```
### Get all USD geo prims in a scene
```python
from pxr import Usd, Tf
import maya.cmds as cmds

basePrims = cmds.ls(type = "mayaUsdProxyShapeBase")

for basePrim in basePrims:
    path = cmds.getAttr(basePrim + ".filePath")
    
    stage_ref = Usd.Stage.Open(path)
    
    for prim_ref in stage_ref.Traverse():
        if prim_ref.IsA(Tf.Type.FindByName('UsdGeomMesh')):
            print(prim_ref.GetPath())
```
### Add a Maya object to the stage

## Import / Export Commands
### Create a new USD file
```python
from pxr import Usd, UsdGeom

# Create a new USD(A) file
stage = Usd.Stage.CreateNew('F:\Maya Projects\Learning USD\Hello.usd')

# Define a transformation primitive (container)
xformPrim = UsdGeom.Xform.Define(stage, '/hello')

# Define a sphere primitive under the xform
spherePrim = UsdGeom.Sphere.Define(stage, '/hello/world')

# Save the stage
stage.GetRootLayer().Save()
```
Note:  
When made like this, USDA can be read like a text file. USD can't.

### Importing a USD file as Maya nodes
```python
import maya.cmds as cmds

cmds.mayaUSDImport(file="F:\...\Kitchen_set.usd")
```

### Referencing a USD file to act as USD prims
```python
import maya.cmds as cmds

file_path = r"F:/.../Kitchen_set.usd"

proxy = cmds.createNode("mayaUsdProxyShape", name="Kitchen_setShape")
cmds.setAttr(proxy + ".filePath", file_path, type="string")
```
### Exporting a file

### Import a specific object and place it in the stage
### Replace an object's attributes
### Check whether or not a file is empty / missing

## Testing Code
```python
from pxr import Usd, Tf 
import maya.cmds as cmds 
basePrims = cmds.ls(type = "mayaUsdProxyShapeBase") 
for basePrim in basePrims: 
    path = cmds.getAttr(basePrim + ".filePath") 
    stage_ref = Usd.Stage.Open(path) 
    for prim_ref in stage_ref.Traverse(): 
        print(prim_ref)
        print(prim_ref.GetPath())
        print("Prim:", prim_ref.GetPath())
            
        # Print type name
        print("  Type:", prim_ref.GetTypeName())
        
        # Print all attributes
        for attr in prim_ref.GetAuthoredAttributes():
            print(f"    Attribute: {attr.GetName()} ({attr.GetTypeName()})")
        
        # Print all properties (attributes + relationships)
        print("    All properties:", prim_ref.GetPropertyNames())
        
        if prim_ref.GetTypeName() == "Sphere":
            print("Success")
            attrName = "radius"
            attr = prim_ref.GetAttribute(attrName)
            print(attr.Get())
            
            attrName2 = "orientation"
            attr2 = prim_ref.GetAttribute(attrName2)
            print(attr2.Get())

```
```python
from pxr import Usd, Tf 
import maya.cmds as cmds 
basePrims = cmds.ls(type = "mayaUsdProxyShapeBase") 
for basePrim in basePrims: 
    path = cmds.getAttr(basePrim + ".filePath") 
    stage_ref = Usd.Stage.Open(path) 
    for prim_ref in stage_ref.Traverse(): 
        print(prim_ref)
        print(prim_ref.GetPath())
        print("Prim:", prim_ref.GetPath())
        hello = prim_ref
            
        # Print type name
        print("  Type:", prim_ref.GetTypeName())
        
        UsdGeom.XformCommonAPI(hello).SetTranslate((4, 5, 6))

```