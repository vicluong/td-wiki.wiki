# Monthly 1
## Week 1
### Time
Learning basic USD / watching tutorials (1 hour)
Trying to install USDView (30 min)
Fixing Maya (15 min)
Setting up the wiki (45 min)
Learning/Looking at documentation (3 hour)

#### Problems / Took longer than expected
Documentation is either in odd/bad documentation or all over different forums
Able to induce change within Maya to USD objects BUT unable to find the commands to affect its schema

### Goals
Understand all basic USD terminology

Able to import files

### To-Do:
Can check whether or not a file is empty/missing  
Able to export files  
Able to add objects into the stage  
(And then make USD form and not Maya?)  
Able to import objects and replace their link with a new one  

Overarching goals:
Learn the fundamentals and understand the mechanics necessary for the next self-learning day

## Week 3
t

## Week 4
Pre-reqs:
- ???
- Must select the folder of where the assets normally specify for the given stages
  - Due to how two folders with folders within them can have the same name, meaning they could replicate each other if done from the highest folder in the hierarchy
- Variant search is for if the default variant is invalid
#### To-Do:
- Record a video
- Clean-up code
  - Get rid of old code & unnecessary/obsolete variables
- Rename everything correctly (Change "Missing References to Missing References & Variants") & Change Icons
- (Perhaps) Change Terminology - Find -> Fix / Missing -> Bad 
- (Maybe) Finish Select Prim Through Table
#### Edge cases
- Done for now
#### Additional Completions
- Added the ability to select objects through the table itself
  - Focus is more for selecting through outliner than focusing on where it was prior
- Utilises relative path (./) where applicable
- Add the ability to fix missing variants
- Auto-linking (Button up top) (References only)
- Grant option to use relative where available vs absolute path (Button) (References only)
#### Edge cases - Complete
- No project set
- No USD in the scene
- No input for reference path when confirming
- Invalid reference path (wrong extension instead of usd or usda)
- Confirming reference change when the main folder has been changed but not pressed to refresh references
- Two or more USD in the scene
  - Could add separations in the table for each USD object
- Multiple references for one prim
#### Notes
- Took a lot of time to finish allowing for the ability to search through multiple stages and/or multiple references within one prim
- Auto-Find feature assumes that file name is still correct
- Not enough time to make -> Auto find latest version (Button on top) (References only)
# Monthly 2
## Week 1
### What I Did
- More tutorials on Houdini (general not Python-related)
  - I found myself just lacking basic understanding of any terminology so I just had to step back for a moment
- Tutorials on crowd sim in Houdini
- Light research into crowd sim in general
  - MASSIVE and Golaem (M&E Collection)
  - Both of which would require extra payment
### What I Learnt / Terminology
- Houdini Crowds
  - Agents (Packed primitives)
- Crowds (How did MASSIVE do it)
<img width="720" height="400" alt="image" alt="Screenshot 2026-03-23 070936" src="https://github.com/user-attachments/assets/af9d5e28-64e9-45b5-b672-72c144ef4eeb" />  

### Questions / Struggles
What EXACTLY did Raph say wasn't integrated into the pipeline?
- Can't the FX do it themselves like any other USD file?
What is the standard pipeline regarding USD at ALA?
- Maya/Mari into Houdini?
- Maya and Houdini into Katana?
- Would FX ever be seen in Maya again or go straight into Katana?
- How are things saved into the pipeline at ALA?
  - Couldn't find the file that the FX team were working on
- I'd like to get some sort of USD file that combines a whole bunch of USD things?
What is the standard pipeline IN GENERAL regarding USD?
- I already know how it works for each department. How does specifically data flow between departments?
- Make a graph of it later
Unrelated
- How are Maya Variant Sets made from the user's perspective? (I can program that)
- https://github.com/Autodesk/maya-usd/discussions/1054 - This discussion states that there isn't currently a variant editor as of October 2024
- People use Bifrost for USD Variant Sets
### Links
Houdini - Crowd Docs  
https://www.sidefx.com/docs/houdini/solaris/houdini_crowd_procedural.html

CGWiki - Crowds  
https://tokeru.com/cgwiki/HoudiniCrowd.html

Houdini - Crowds Playlist  
https://www.youtube.com/watch?v=aNO3NOIxYJU&list=PLXNFA1EysfYn5uB5YcogIok50AcwojgEW

Houdini - Crowds Interoperability (USD)  
https://www.youtube.com/watch?v=MQy8RRumQtE

Houdini - USD Basics  
https://www.sidefx.com/tutorials/usd-basics-with-solaris/

Houdini Course - Solaris Tutorial  
https://www.houdini-course.com/BASICS/692/379  

## Week 3
### Early Research & Considerations
What is my purpose in this project?
- Allow for quicker file transfer that is supported by proper file organisation/management
- Allow for the creation of tools that could help the project
- Coordinate with Production and provide them with information about all files

### Figma / Prototyping
#### Without a DCC
- Ability to create tasks/folders
- Ability to add files to these folders from wherever
- Need to be able to open this from somewhere - such as an .exe
  - I need to either have the modules (e.g. PySide) installed already or have the module within the .exe
  - E.g. A standalone desktop app

#### With a DCC
- Ability to files to tasks

### What needs to be done?
Start small. Build what is necessary. Expand from there.
#### High Priority
- Create a folder structure (manually) and figure out what the structure should look like with production

#### Variable High Priority
For things that could be done sooner if I make good progress
- Create the app as a standalone
  - Means I would need to research making the standalone app

- Create the ability to add folders/tasks to the project

- Find a way to share this information with production quickly
  - Would need coordination with production
  - Needs much more research on my end
  - While necessary, this can be saved for when the app is somewhat functional
  - Parse the information as either a readable text file OR something readable for another software (e.g. json)
  - As simple as a text file for now

- Allow for the ability to add files like the DCC
  - Means I would need to research making the standalone app

#### Middle Priority
- Make a Maya version of the tool
  - Simple prototype
    - Two buttons (for navigation) then pages (for selecting the task)
    - Refresh button
    - Export button
  - Description file for the future that is just a text file describing what it is
    - For simplicity's sake, it must be manually edited (but I can give it a template inside)
    - Consider ability to edit within the GUI (with the need to press a button)

#### Low Priority
- Potential creation of a Discord/Slack bot to provide updates/send messages based on what is currently going on
- Creation of some sort of excel spreadsheet IF the software/website for production doesn't have support for easy input of data
- Images seem hard to do - not worth it for their utility

#### Really Little Priority
- Assignment of Tasks
  - Seems difficult for not enough utility

### Concerns / Questions
#### Guard rails
- ANY manipulation/creation of files must ensure that two people can't edit the file at the same time
  - For a VERY SIMPLE locking mechanism, consider the use of a .lock file - check if a .lock file exist before creating something (else provide an error)
  - Should I exclude saving over files to make things easier?
- Click interaction only
  - Pressing Enter should NOT activate anything - Too many buttons that it could activate
- Should I implement other guard rails like in Flow OR focus on other things that require priority?
#### Extra Things
- Provide the option to export in different file types
  - Should I provide the option to export multiple different file types at the same time?
- Implement drag and drop for files in the standalone app?
  - Should I apply restrictions so that file types like .mb can only be uploaded in the DCC only?

# Monthly 5
## Learning how to update packages and dependencies using rez
### Current:
- maya_usd
- materialx
- mayaUsdPlugin
  - Plug-In version: 0.30.0
  - API version: 20250300
- usdview
  - 25.02.0
  - int_packages
- usd
  - 25.02.0
  - int_packages

### Needed:
- t

### Interactions:
Maya: 
- Maya 2025: maya_usd v{}

USDView:
- t

Houdini:
- Currently works

Situations:
- Prop uses mltx image directly connected to mltx standard surface (Simple)
  - USDView (direct)
    - Works in Renderman
    - Doesn't work in GL/Storm
  - USDView (Flow)
    - Works in Renderman
    - Doesn't work in GL/Storm
  - Maya
    - USD Preview and MaterialX work in VP2
  - Houdini
    - Works: Houdini VK, Karma CPU
    - Doesn't work: Storm 
    - Change occurred: Karma XPU, Renderman (All)

- Prop uses mltx image directly connected to mltx openpbr surface (Simple)
  - USDView (direct)
    - Doesn't show in either renderers
  - USDView (Flow)
    - Doesn't show in either renderers
  - Maya
    - USD Preview and MaterialX don't work in VP2
  - Houdini (Requires 21.0 for OpenPBR)
    - Works: Houdini VK, Karma CPU
    - Doesn't work: Karma XPU, Storm
    - Unavailable: Renderman (All)

- spFogGround02_Mat
  - Maya
    - MaterialX don't work in VP2

- "MAYAUSD_VP2_USE_ONLY_PREVIEWSURFACE"
  - It does work

What this means:
- USDView can't render MaterialX in GL/Storm renderer

What next:
- Check if complicated textures (like spFogGround02_Mat) work with USDPreviewSurface
  - Find which one to use out of propTest01, propTest04 or propTest07
- Update MaterialX to make either Maya or USDView (preferred) work to show MaterialX

## USDView Error
This is a RenderMan/USD material rendering failure, and the root cause is actually pretty clearly buried in the noise: it's a broken MaterialX installation, not a problem with your shading network itself.

The real error

Look for this line, repeated twice near the very end:

D02001 TgPathDLOpen: Bad DSO found: .../materialx/1.38.8.3/.../libraries/stdlib/stdlib_defs.mtlx (...: invalid ELF header)

and

S10012 Could not load bxdf plugin ".../libraries/bxdf/standard_surface.mtlx"
S10012 Could not load bxdf plugin ".../libraries/stdlib/stdlib_defs.mtlx"

"Invalid ELF header" means RenderMan is trying to load stdlib_defs.mtlx and standard_surface.mtlx as if they were compiled shared-object plugins (.so files), but they're actually plain MaterialX XML definition files. ELF is the binary format Linux uses for executables/shared libraries — an XML file obviously isn't one, hence "invalid ELF header." RenderMan's plugin loader (TgPathDLOpen) is being pointed at the wrong file type/location for these core MaterialX definitions.

Why everything else looks broken

Once RenderMan can't load the base .mtlx definitions (ND_mix_color3, ND_screen_float, standard_surface, etc.), every single node in your spFogGround02_Mat network that references those node definitions fails to validate. That's why you get hundreds of cascading:

Node interface error: Input 'X' doesn't match declaration
Invalid or mismatched reference parameter
Unknown or mismatched input parameter

These aren't hundreds of separate bugs in your shader graph — they're all downstream symptoms of the two .mtlx definition libraries failing to load. Same with Unable to create Osl Shader and Could not find an input named 'texcoord' — once the interface declarations are missing, RenderMan can't correctly map connections, so it also drops texcoord wiring on nodes like BaseColor_4 and cloud_02.

Finally, Failed to compile shader for prim /spFogGround02/geo/spFogGround01_Model is the terminal failure — the whole material fails to compile as a consequence of the above.

What to check
Your RMAN_MATERIALX_PATH / plugin search path — it's currently pointing RenderMan's plugin loader at /mnt/ala/software/int_packages/materialx/1.38.8.3/.../libraries/..., which holds the standard MaterialX XML shader-definition files, not compiled RenderMan plugins.
Compare against a known-good RenderMan 26.3 setup — RenderMan ships its own bundled MaterialX libraries under /opt/pixar/RenderManProServer-26.3/lib/...; typically you don't need to (and shouldn't) redirect it to a separate MaterialX install for the base stdlib/bxdf definitions.
It looks like an environment/rez package (int_packages/materialx/1.38.8.3) is injecting a path that shadows or conflicts with RenderMan's built-in MaterialX resources — worth checking with whoever manages that studio rez package.


## rez-env usd-<version> renderman-26.3 -- env | egrep -i 'MATERIALX|MTLX'
The trailing -- tells rez "everything after this is the command to run inside that resolved environment," rather than more package requests.

env
Inside that resolved environment, env is run — it's a standard Unix command that prints every environment variable currently set, one per line, in NAME=value format. This dumps the entire environment as rez has configured it for this specific combination of packages.

| egrep -i 'MATERIALX|MTLX'
The output of env is piped into egrep, which filters lines using a regex pattern. -i makes it case-insensitive. The pattern 'MATERIALX|MTLX' means "match any line containing either the substring MATERIALX or MTLX," so this filters the huge env output down to just the handful of lines relevant to MaterialX.