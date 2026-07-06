# General Information
Mainly used in VFX and animation to manage pipelines  
https://github.com/AcademySoftwareFoundation/rez

rez is an environment builder/manager.

All the packages already exist on disk so rez picks the ones needed at the time.

What I rez build locally does NOT affect the rez being used by the render farm.

# Common Commands
```
rez build -ic
```  
Used to build and locally install packages from source, managing the build process across different configurations (variants).  
-ic = install (into local packages path) && clean build (removes previous build artifacts )

<br>  

```
rez env [insert_packages]
```
Creates a temporary shell environment with the specified packages resolved and loaded.  
Sometimes, certain packages will have variants. To access those variants, you specify the version listed in the variant.  
It also allows you to call commands that can only be called when certain packages are available.
E.g. 
``` python 
variants = [
  [houdini-20.0],
  [houdini-20.5, ocio-21]
]
rez env houdini_pipeline houdini-20.5
```
This will cause ocio-21 to be loaded. It also allows for you to use the hython command that is used in the houdini_pipeline package.

```
rez release
```
Releases the package in the working directory. Ensure I'm in main and have bumped the version. Tell IT to reboot the render farm when any package is released that affects the farm.
```
rez pkg-ignore [package_name-1.2.3]
```
This will cause the package to be ignored. For when there is a bad package that needs reverting back to an older version. E.g. rez ignore maya_pipeline-1.36.1
# Troubleshooting
When troubleshooting, consider two things. Restarting things and comparing things.

Restart:
- Scene
- DCC (e.g. Houdini)
- Computer
  - For the ALA pipeline, restarting the computer restarts the server connection.

Compare:
- Logs
- Env keys
- Turret cache
Use Meld to compare two different files.

Use Alt + z to word wrap on VSCode to make long lines of code visible.