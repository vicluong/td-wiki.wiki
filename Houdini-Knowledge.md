# Karmaboy
## Topnet1
This is where things are rendered, denoised, ocio converted, made into video and published.

Here is a breakdown of what each node in the graph does.
### Scheduler
* **`alatractorscheduler1`**: A scheduler designed to dispatch heavy tasks (like simulations and renders) to a studio render farm running Pixar's **Tractor**.
### Set Contexts
* **`contextwedge1`**: This is a **Wedge** node. It creates multiple work items by iterating over a set of variables or attributes. In your case, it sets up the "contexts" (e.g., different shots, passes, assets, or lookdev variations) that drive the rest of the graph.
* **`alafilter1`**: A Filter node used to isolate specific work items based on a condition (e.g., separating rendering tasks from publishing tasks, or filtering by a specific pass).
* **`turret_cache_gen`**: Generates or cooks a specific cache file related to an asset (labeled "turret").
* **`partition_by_context` (Partition by Attribute)**: This groups or bundles the incoming work items together based on a specific attribute (likely the context name). This prevents downstream steps from running out of sync.
* **`copy_turret_usd_attrs` (Attribute Copy)**: This copies specific USD attributes (`*usd_*`) from one work item or setup to another, ensuring the render job has the correct metadata.
### Render
* **`render` (ROP Fetch)**: This triggers the actual scene rendering via a ROP located at `/obj/lopnet1/ala_usdrender1` (likely a Karma or Arnold USD render node). It generates the raw images.
* **`ala_denoise1`**: A custom or studio-specific node that applies a denoising pass (like Intel OIDN or NVIDIA OptiX) to the freshly rendered images to clean up sampling noise.
* **`ala_ocioconv1`**: An **OpenColorIO Color Converter**. It converts the rendered images (usually linear EXRs) into a review-friendly color space (like sRGB or Rec.709) suitable for a QuickTime movie.
### Publish
* **`partition_by_pass_per_context` (Partition by Attribute)**: Groups the render paths together so they can be published as cohesive image sequences rather than individual frames.
* **`submit_for_review` (ALA SG Review)**: A ShotGrid integration node. It takes the processed frame sequence, likely compiles it into a movie file, and uploads it to ShotGrid as a new **Version** for dailies review.

# ALA Houdini Reviewing & Rendering
## alacontext1
Where the variables for a specific context are stored to be used across the file.
- This variables such as context, context_type, asset, shot, sequence, step, task, project, shotstart, shotend, framestart and frameend.
- Some of these variables might be blank too (e.g. no asset when in a shot context.

## lopnet1
This is where the scene is set up.
When given the context variables, turret reads in the usd files related to the context for later rendering.

## topnet1
This is where things are rendered, denoised, ocio converted, made into video and published.

# Terminology
Dirtying - Clear any existing caches/frozen states (so the opposite of dirtying)
