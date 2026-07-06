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

# Flow / ShotGrid / ShotGun
https://developers.shotgridsoftware.com/e95205a8/?title=An+Overview+of+Toolkit  
## ShotGrid Toolkit (SGTK)
- Toolkit is a Pipeline Toolkit based on the ShotGrid platform - it makes it easier to write and install tools for a studio.
- Toolkit is filesystem based - it helps you organize where things are stored on disk so that what you have on disk is nicely structured.
- Toolkit is an assistant - it does not try to take over or abstract the data in your pipeline, but rather is there to provide artists with compelling tools to make finding information easier and avoid making mistakes.
- Toolkit is helping you to share work by storing all of its publishes in ShotGrid. Toolkit makes it easy to share updates and work that is going on across a production.
## Evolution
<img width="650" height="400" alt="image" src="https://github.com/user-attachments/assets/98a0271c-8055-4525-966c-8b4dd3638cfc" /> 
 
When you set up a new project, you use a template configuration. This is a predefined config containing engines and apps, filesystem configuration, and other settings. Toolkit can build upon existing project configurations so that it is refined with each new project.

<img width="650" height="400" alt="image" src="https://github.com/user-attachments/assets/f30533ff-770d-4446-8550-b11376d6cf6d" /> 
 
Toolkit helps create a consistent folder structure.

<img width="650" height="400" alt="image" src="https://github.com/user-attachments/assets/b7c27ceb-8831-4acd-9c36-1e7fbc71fe3a" />

- Once the filesystem structure has been created, Toolkit knows the relationship between a folder on disk and the ShotGrid object that the folder came from. This is important, because it allows Toolkit to easily associate an object in ShotGrid with a folder or disk, or file, when publishing, loading or resolving paths. 
- It also relates to what we call the context or sometimes the current work area. The context object is part of the Toolkit Core and tracks the current thing that is being worked on. It is a central mechanism when Toolkit resolves filesystem paths.
- The context can be created either from a ShotGrid object, such as a Task, Asset or Shot, or from a path on disk. 
- When apps are running, they can always access the context, and this makes it easy to construct apps that have no knowledge of the filesystem naming conventions or whether the app is used in an Asset or Shot pipeline. This is all handled by the Toolkit Core API and the context.
## Filesystem Templates
The Toolkit Core contains a system for handling file paths. It is called the Templates System. Since Toolkit is filesystem based, apps will need to resolve file paths whenever they need to read or write data from disk. Apps are filesystem-structure agnostic, meaning that they don’t know how the filesystem is organized. The template system handles all this for them.
Templates Configuration Files are files that contain all the important filesystem locations for a project. A Template looks something like this:

```maya_shot_publish: 'shots/{Shot}/{Step}/pub/{name}.v{version}.ma'```

- It defines a path which contains certain dynamic fields. Each field can be configured with validation and typing.

```
# get a template object from the API
>>> template_obj = sgtk.templates["maya_shot_publish"]
<SGTK Template maya_asset_project: shots/{Shot}/{Step}/pub/{name}.v{version}.ma>

# we can use the template object to turn a path into a set of fields...
>>> path = '/projects/bbb/shots/001_002/comp/pub/main_scene.v003.ma'
>>> fields = template_obj.get_fields(path)

{'Shot': '001_002',
 'Step': 'comp',
 'name': 'main_scene',
 'version': 3}

# alternatively, we can take a fields dictionary and make a path
>>> template_obj.apply_fields(fields)
'/projects/bbb/shots/001_002/comp/pub/main_scene.v003.ma'
```

<img width="650" height="400" alt="image" src="https://github.com/user-attachments/assets/e38d264a-7a45-4112-9b26-c01b4c516508" />

Toolkit therefore splits the field resolution into two distinct phases: some fields are populated by the context and some fields are populated by the business logic inside the app:
- Context fields (Shot, Step, Asset, etc) are fields that we want to ensure are resolved outside of the app in such a way that the app’s logic will not have to have code that specifically handles concepts such as Shots and Assets.
- Business logic fields that are directly associated with the particular business logic of the app. 
 - In our example of a publish app, the business logic consists of the name and the version fields.
This way, apps can be designed that are not tied to a particular filesystem layout. We believe this is an important aspect of building good pipeline tools.
```
# start with an empty fields dictionary
fields = {}

# first let the context populate all its fields
fields.update( self.context.as_template_fields( publish_template_obj ) )
# fields is now {'Shot': '001_002', 'Step': 'comp' }

# now the app can add its business logic
fields["name"] = "main_scene"
fields["version"] = 234

# and finally the app can produce the path it needs in
# order to save out the file
path = publish_template_obj.apply_fields(fields)
```
## Environments
<img width="650" height="400" alt="image" src="https://github.com/user-attachments/assets/849e0be6-0481-4fdc-a706-3f816bff5782" />

A Toolkit project configuration contains a collection of environments. An environment is a configuration file that defines a collection of apps and engines and all their configuration parameters.
When Toolkit starts up, it needs to decide which environment to initialize. This is done via a piece of Python code called a **hook**, where you can add your own business logic. The **context** object is passed into this piece of code and this is often what is used to determine which environment to use.
- If you are working on character rigging and start up Maya, you probably want a different collection of apps than if you are doing lighting on a shot. Furthermore, the apps can be configured differently depending on how you want them to operate, so a review app for rigging may be generating a turntable, whereas the same review app is doing a playblast using the shot camera when an animator runs it.
- This makes it possible to configure separate collections of apps for different parts of the pipeline. Furthermore, you can also update them independently and even have different supervisors managing them separately.

## Hooks
Hooks are small snippets of Python code, allowing you to customize parts of the app as part of your configuration. For example, if we are building a loader app which should work both in Nuke and Maya, there will need to be code that handles the actual file load and this code will have to be different in Nuke and Maya. The App comes with a default hook which contains a base level implementation, meaning that the app will work fine right out of the box. However, if you want to customize the behaviour you can copy that hook file into your configuration and Toolkit will use that code instead.

# Tank
<img width="904" height="1167" alt="image" src="https://github.com/user-attachments/assets/56876678-0afd-4b51-81a7-dc55ed17e75b" />
<img width="906" height="464" alt="image" src="https://github.com/user-attachments/assets/82d5e7ef-1f99-4322-a7a9-53838d8f28e0" />
