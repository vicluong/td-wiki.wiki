# Pixie Dust
## LOP network
- (Light Operator Network)
- A top-level container used in Houdini to house nodes that generate, organize, and edit USD (Universal Scene Description) scenes for layout, lighting, and rendering
- Differs to a LOP import node that imports USD data into the SOP context

## Unpacking
- Ensure when unpacking usd, fbx, alembics or others file to check if it worked by checking the primitives/polygon count has changed.

# Karmaboy
## alacontext1
Where the variables for a specific context are stored to be used across the file.
- This variables such as context, context_type, asset, shot, sequence, step, task, project, shotstart, shotend, framestart and frameend.
- Some of these variables might be blank too (e.g. no asset when in a shot context).

## lopnet1
This is where the scene is set up.
When given the context variables, turret reads in the usd files related to the context for later rendering.
* **`import shot`**: A turret read node that, given a context, can read in a USD scene.
* **`karmarendersettings`** and **`karma1`**: Two nodes that allow for rendering in Karma.

## topnet1
This is where things are rendered, denoised, ocio converted, made into video and made into reviewable files on ShotGrid.

### Scheduler
* **`alatractorscheduler1`**: A scheduler designed to dispatch heavy tasks (like simulations and renders) to a studio render farm running Pixar's **Tractor**.
### Set Contexts
* **`contextwedge1`**: This is a **Wedge** node. It creates multiple work items by iterating over a set of variables or attributes. In your case, it sets up the "contexts" (e.g., different shots, passes, assets, or lookdev variations) that drive the rest of the graph.
* **`alafilter1`**: A Filter node used to isolate specific work items based on a condition (e.g., separating rendering tasks from publishing tasks, or filtering by a specific pass).
* **`turret_cache_gen`**: Generates or cooks a specific cache file related to an asset (labeled "turret").
* **`partition_by_context` (Partition by Attribute)**: This groups or bundles the incoming work items together based on a specific attribute (likely the context name). This prevents downstream steps from running out of sync.
* **`copy_turret_usd_attrs` (Attribute Copy)**: This copies specific USD attributes (`*usd_*`) from one work item or setup to another, ensuring the render job has the correct metadata.
### Render
* **`render` (ROP Fetch)**: This triggers the actual scene rendering via a ROP located at `/obj/lopnet1/karma1` (a Karma USD render node). It generates the raw images.
* **`ala_denoise1`**: A custom node that applies a denoising pass to the freshly rendered images to clean up sampling noise.
* **`ala_ocioconv1`**: An **OpenColorIO Color Converter**. It converts the rendered images (linear EXRs) into a review-friendly color space (like sRGB or Rec.709) suitable for a QuickTime movie.
### Publish
* **`partition_by_context1` (Partition by Attribute)**: Groups the render paths together so they can be published as cohesive image sequences rather than individual frames.
* **`submit_for_review` (ALA SG Review)**: A ShotGrid integration node. It takes the processed frame sequence, compiles it into a movie file, and uploads it to ShotGrid as a new version for dailies review.

# Terminology
Dirtying - Clear any existing caches/frozen states (so the opposite of dirtying)
