# General Information
Mainly used in VFX and animation to manage pipelines  
https://github.com/AcademySoftwareFoundation/rez

# Common Commands
```
rez build -ic
```  

<br>  

Used to build and locally install packages from source, managing the build process across different configurations (variants).  
-ic = install (into local packages path) && clean build (removes previous build artifacts )
```
rez env [insert_pipeline]
```
Creates a temporary shell environment with the specified packages resolved and loaded.