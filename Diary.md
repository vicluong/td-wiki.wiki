# Studio 2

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
    - Service keys provide metadata - for licensing purposes (if there are a limited amount of licenses for a software, limit the uses of the software) or for port issues
      - The port issues are due to the "head" node spinning up the server and ensuring that only one port is reserved for that node - make sure two can't spawn
    - houdini_mq = houdini message queue
  - Issue 2: karmaboy/katanaboy not included in title of task/job
  - Issue 3: Noted that karmaboy jobs run indefinitely if there is an error when a work item fails
    - Houdini works differently to all the other tasks. Rather than communicating to each separate task to perform an action, like killing off, the server talks to the "head" node of the topnet that then communicates to the work items it is in charge of

16/07/26:
- Some of first half spent adding service key and changing job title to make karmaboy/katanaboy clearer and checking indefinite job run conditions
- Explored infinite stall issue by checking the houdini_pipeline tractor code
  - Seemed to be using the command tq.kill() when it doesn't exist
  - Getting a key issue instead where a task doesn't exist
  - After fixing issue with dictionary / key, scheduler still keeps tracking tasks if 0 tracked tasks
    - Need to find a way to stop the service fully and not just interrupt the main task
- Added confirmation box for when publishing a playblast to check if they want to override the old one if a file already exists
  - For next day, check condition if playblast is made first and then a new one is published afterwards
    - It shouldn't cause a popup - I would need to check if the reviewable exists on ShotGrid rather than the file itself

20/07/26:
- Fixed checking reviewable for playblast and also fixed bug that publishes playblast even if unchecked in first hour and a half
- Continued work on infinite stall for the rest of the first half of the day and some of the second half of the day
  - Managed to stop cook on 0 tracked tasks after a timeout period BUT it turns out there are times when there are tasks that are kept alive but not tracked
  - How do I track these keepalive tasks?
  - Told to hold off until Anthony returns
- Continued work on creating MaterialX & USDPreview surfaces together for the rest of the second half of the day
- Taught how to install a new version of Nuke by Andrew
  - Safe way: Bring it in as a local package and change the version number and change config to show the new icon. Also update dependencies 

21/07/26:
- Continued work on creating MaterialX & USDPreview surfaces together for most of the day
  - Was able to set up a HDA that duplicates the material library into the hda that then removes the materialx links
- Learnt a bit more about updating an app package from Andrew / released Nuke 16.1.3

22/07/26:
- Continued and finished work on creating MaterialX & USDPreview surfaces together for the first half of the day
  - HDA wasn't able to duplicate a node in during locked mode so I created a materiallibrary that is editable inside and copied the materials into it when the input changes
- Trying to fix issue where setPieces cause publishing issues when in the animation step/task (and completed)
  - Animation step/task accepts anim caches and setPieces (for set dressing, whatever that is) as publishable items
  - Issue is that the usd publish expects variants, which the animation version of the setPiece does not have
  - Is publishing setPieces even necessary? Has it been done before in the past?
  - Issue solved through two directions: first by moving setPiece to proper set and second by not showing set pieces when publishing animation
- Issue when bringing in usd objects in a fog scene from Mason (and sort of completed)
  - Worked by creating the scene from fresh
- Issue that Houdini crashes on specific interactions:
  - Like interacting with tools or opening a new file through ShotGrid
  - Linked to Qt6 - it crashes when importing Pyside6 or Qt6 EVEN if there is a try except block

23/07/26:
- Stopped progress on creating MaterialX & USDPreview surfaces together
  - Found that the preview surfaces dont share images so all textures don't work for preview
  - Talked with leads and decided to just exclude MaterialX from rendering in viewport through environment variable MAYAUSD_VP2_USE_ONLY_PREVIEWSURFACE
- Quick check in on the Houdini crashes for Houdini 21
  - Qt related
- Issue where setPiece wasn't showing up in set
  - Told by Alex to hold off on that
- Continued work on Mari to Houdini
  - After talking with Rowan, shift after from using turret and USD to just importing and exporting textures to and from Mari and Houdini

27/07/26:
- Absent

28/07/26:
- Absent

29/07/26:
- Continued work on Part 2 (File to Houdini) of Mari to Houdini pipeline

30/07/26:
- Shelf button added to change resolution settings to 2K 2.39:1
- Changed gate mask to be on by default when setting alexa/cinematic settings
- Nearly completed work on Part 2 (File to Houdini) of Mari to Houdini pipeline
  - UDIMs and variants are able to be detected

# Studio 3

17/08/26:
- Term catchup in the first quarter
- Continued work on Mari to File from the second quarter onwards:
  - Decided on creating a button that opens the export manager with the correct options
  - Having trouble on how to change the root path of the export of the export manager
- Raw renders issue in the last quarter:
  - Denoised renders from lighting don't retain information like raw renders do - there needs to be a way to pass in both
  - Solution was to create an additional pass for each pass that is for the raw with the suffix _raw

18/08/26:
- Continued work on Mari to Houdini all day:
  - Used the inbuilt ExportWidget to show and edit for Mari to File
  - Added more options for the File to Houdini side to make things easier for surfacers
  - Mostly completed - needs some error checking and pop-ups

19/08/26:
- Refined the Mari to Houdini pipeline and created the wiki page
  - Awaiting dry run to put it on pipe
- Added the ALA Modelling Template HDA to template directory

20/08/26:
- Moved desks to where Production was
- ALA Modelling Template needs TD help. Issue include:
  - Implementing relative pathing for copnet
  - Fixing topnet
- Dry run for Mari to Houdini pipeline successful

24/08/26:
- Absent

25/08/26:
- Absent

26/08/26:
- Arrived in the second quarter / catching up on things in the second quarter
- Fixing naming issues with the Texture Importer HDA - Mari to Houdini pipeline
  - It includes my UID that I want to remove
  - Can't edit the HDA directly in text edit (but perhaps I could if I unpacked it)
- Fixing modelling template
  - ROPs won't properly create the exrs
  - Locally it works but on tractor it doesn't

27/08/26:
- Continued working on fixing the modelling template

31/08/26:
- Continued working on fixing the modelling template

01/09/26:
- Finished working on the modelling template in the first half
  - Forced use of GPU when rendering in order to utilise the new copnet
- Started and finished working on the base integration the Geometry Clip Sequence node into the fx template from start of day till end of third quarter
  - Allows for splitting animation/sims into smaller usd files
  - Only for WIP

02/09/26:
- Worked on publishing the geometry clip sequences for whole day

03/09/26:
- Worked on publishing the geometry clip sequences for whole day

07/09/26:
- Able to run a job that renders modelling template as a karmaboy
  - Error when creating contact sheets as a karmaboy
- Help modellers with learning the modelling template and adjusted settings for modelling template
- Pivoted to creating the auto lighting diagnostic - Houdini to Nuke
  - Plan: Custom Houdini that runs a houdini_pipeline script that runs a Tractor job that runs the nuke_pipeline that runs the lighting_diagnostic script and review tractor job

08/09/26:
- Working on auto lighting diagnostic for first half of the day
- Absent due to family medical emergency

09/09/26:
- Absent due to caring for family member

10/09/26:
- Working on auto lighting diagnostic for whole day

14/09/26:
- Working on auto lighting diagnostic for whole day

15/09/26:
- Absent due to sickness

16/09/26:
- Working on auto lighting diagnostic for whole day

17/09/26:
- Finished auto lighting diagnostic

21/09/26:
- Working on karmaboy for modelling for whole day

22/09/26:
- Working on lighting template troubleshooting for whole day
- Working on karmaboy for modelling for whole day

23/09/26:
- ILM FX speakers in first quarter
- Working on lighting template troubleshooting for whole day
  - Issues have arisen given that one shot/file can include multiple contexts and shots
- Working on karmaboy for modelling for whole day

24/09/26:
- Worked on and completed lighting template troubleshooting for whole day

28/09/26:
- Working on karmaboy for modelling for whole day

29/09/26:
- Karmaboy for modelling merged into master
- Working on direct farm submission for lighting in Houdini for whole day

30/09/26:
- Working on direct farm submission for lighting in Houdini for whole day

01/10/26:
- Had a talk from Senior 3D Lead & TD (Corin Sadlier) from Buck Studios in first quarter
  - Mentioned they were looking for junior TDs
- Working on direct farm submission for lighting in Houdini for whole day

05/10/26:
- Public holiday

06/10/26:
- Working on direct farm submission for lighting in Houdini for whole day

07/10/26:
- Working on direct farm submission for lighting in Houdini for whole day
- Fixed an issue (that I overlooked) where there was no standardised version for all the passes
  - This was fixed by publishing a hip file that serves as the standardised version to be passed to all the other passes
  - Required some cooperation with the lighters so that they pushed their version number ahead of the highest pass version number to avoid conflicting versions

08/10/26:
- Had a talk from Jamie Sutanto (Houdini TD from Netflix Animation Studios) in middle of first half
  - They also come to our desks to personally chat with us
- Working on direct farm submission for lighting in Houdini for whole day

12/10/26:
- Worked on fixing the modelling template for karmaboy
  - Change the ROP nodes I generated to the ones specified already in the modelling template
- Worked on the USD Rollout
  - When necessary, propogate a publish from rigging to all selected and relevant shots and publish them in anim
- Worked on the Slack bot for mentioning errors on the farm
  - This bypasses missing errors in order to get jobs to finish by adding a Slack message when they error but are bypassed anyway

13/10/26:
- Worked on the Slack bot for mentioning errors on the farm
  - Discussed with Anthony, Rowan and Andrew (at separate times)
  - Original way provides no ability for replies or edits
    - New way that requires API was suggested to Andrew and tentatively accepted if I could provide a mockup and research done
- Worked on the USD Rollout
  - Completed UI and versioning up before handing to Yvonne on the 14th
- Working on direct farm submission for lighting in Houdini
  - Worked on generating dynamic checkboxes for different passes in each shot
- Assigned work on a new task: utilising a draft variable in ShotGrid to delete future shots
  - To be used at the tail-end of the direct farm submission
  - Discussed with Anthony, Rowan and Andrew (at the same time)
  - My opinion was sought and considered

14/10/26:
- Working on direct farm submission for lighting in Houdini for first half (on and off)
  - Making tiny changes here and there
  - Merged into master this day
- Worked on fixing the modelling template for karmaboy and adding the new pass for first half (on and off)

14/10/26:
- Worked on draft deletion
  - Flagging renders to delete in the future to save space

15/10/26:
- Worked on draft deletion

19/10/26:
- Speaker at 10AM(?) - Robbie Beresford - Freelance rigger
- Worked on direct farm submission
  - Fixing things given as notes by Andrew and Rowan
    - Shifting commands to a shell script
    - Shots use their submission value rather than the current viewport context
    - Linked ALA scheduler node values
    - Correct service key expression

20/10/26:
- Worked on direct farm submission
  - Fixing things given as notes by Andrew and Rowan
    - E.g. Unnecessary bash scripts, using the write slots/threads

21/10/26:
- Worked on direct farm submission
  - Fixing things given as notes by Andrew and Rowan
    - E.g. Unnecessary bash scripts, using the write slots/threads
  - Worked on multishot tool
- Speaker at 2PM - Tyson Donnelly - VFX/Comp Supervisor at DNEG

22/10/26:
- Worked on direct farm submission (for the day and also after class)
  - Created multishot tool (and possibly throttled denoise threads)
- Speakers at 2PM - Caitlin Procter and Kate Crisp - Netflix Animation (HR - Workplace Behaviour)

26/10/26:
- Fixed FML and review jobs not sending a contiguous sequence
- Started working on adding LPE nodes for comp builder
