09/07/26:
- Karmaboy - Raph's changes
  - Denoise bypassed for better quality
  - Shutter variance set to 0
  - Better lighting settings
- Folder re-creation issue
  - Unable to unregister then register folders due to a duplicated task
  - Asked for Andrew's help
  - Tasks were created and moved too quickly, causing duplicates
  - Required renaming one of the tasks on ShotGrid

13/07/26:
- Worked on the Friday in the first half
- Mike Seymour talk - AI use in industry
- Assigned to the Mari to Houdini issue by Rowan
  - Researching how Mari to Katana works and what systems I can use and adapt to Houdini

14/07/26:
- Continued work on Mari to Houdini issue in first half
  - Consider adding a MaterialXShader item alongside the PxrSurfaceShader
  - How would I specify what template (channels to export) to use on New File?
- Assigned to issue where some textures are green with Es by Alex in last hour of first half and rest of second half
  - Found to be shader issue from MaterialX since Maya Hardware 2.0 can't show it
  - Temporary fix to add a use default material checkbox to tk_maya_playblast
  - Need to be able to show UsdPreviewSurface when MaterialX fails

15/07/26:
- Continued work on Mari to Houdini issue in first and second half
  - Noted three issues:
  - 1. Creating materials/textures in Mari when in WIP or publishing, which can be passed to Houdini, either as textures themselves or USD files
  - 2. Create something in Houdini (like a turret node read) to bring in textures/USD files automatically
  - 3. Include USDPreview in addition to MaterialX so that in Maya Hardware 2.0, any failures in Materialx it falls back on the USDPreview shader
  - Created HDA specific to surfacing to get USD lookfiles
    - Consider if I can use turret to bring in non-USD files like .tex or .exr files
  - Researched bringing in Arnold/MaterialX textures as USD prims to Houdini to convert to MaterialX
- Rowan philosophy/attitude talk in first half
- Karmaboy issues in last half hour
  - Issue 1: Service key houdini_mq needed to be added to the task to spin off/designate it as a houdini task
  - houdini_mq = houdini message queue
  - Issue 2: karmaboy/katanaboy not included in title of task/job
  - Issue 3: Noted that karmaboy jobs run indefinitely if there is an error when a work item fails

16/07/26:
- First 15 minutes spent adding service key and changing job title to make karmaboy/katanaboy clearer