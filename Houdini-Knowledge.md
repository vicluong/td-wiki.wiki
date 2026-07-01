# Karmaboy
Here is a breakdown of what each node in the graph does.
## Set Contexts
* **`contextwedge1`**: This is a **Wedge** node. It creates multiple work items by iterating over a set of variables or attributes. In your case, it sets up the "contexts" (e.g., different shots, passes, assets, or lookdev variations) that drive the rest of the graph.
* **`alafilter1`**: A Filter node used to isolate specific work items based on a condition (e.g., separating rendering tasks from publishing tasks, or filtering by a specific pass).

## Render

## Publish

# ALA FX Template
This is a **Houdini TOP (Task Operators / PDG)** graph designed to automate a pipeline workflow: wedging/context setup, rendering, generating review copies (with denoising and color conversion), and publishing various assets to **ShotGrid**.

Here is a breakdown of what each node in the graph does, organized by the functional sections labeled in your image.

## 1. Set Contexts (Top Section)
* **`contextwedge1`**: This is a **Wedge** node. It creates multiple work items by iterating over a set of variables or attributes. In your case, it sets up the "contexts" (e.g., different shots, passes, assets, or lookdev variations) that drive the rest of the graph.
* **`fetch_sims` (ROP Fetch)**: This node reaches outside of the TOP network to trigger a Simulation ROP (Render Operator) located at `/obj/work_area/CACHE_sim`. It ensures that any required underlying simulations are baked out first before rendering starts.
* **`partition_by_context` (Partition by Attribute)**: This groups or bundles the incoming work items together based on a specific attribute (likely the context name). This prevents downstream steps from running out of sync.

## 2. Set Render Frame Range & Render (Left Branch)
This stream handles the actual image generation and processing.

* **`alafilter1`**: A Filter node used to isolate specific work items based on a condition (e.g., separating rendering tasks from publishing tasks, or filtering by a specific pass).
* **`copy_turret_usd_attrs` (Attribute Copy)**: This copies specific USD attributes (`*usd_*`) from one work item or setup to another, ensuring the render job has the correct metadata.
* **`render` (ROP Fetch)**: This triggers the actual scene rendering via a ROP located at `/obj/lopnet1/ala_usdrender1` (likely a Karma or Arnold USD render node). It generates the raw images.
* **`merge1`**: Combines parallel task items back into a single stream.
* **`create_pass_attr` (Attribute Create)**: Generates a new attribute on the work items to specify or track which render pass or layer is being handled.

## 3. Review (Bottom Left Branch)
Once images are rendered, this branch prepares them for human review.

* **`ala_denoise1`**: A custom or studio-specific node that applies a denoising pass (like Intel OIDN or NVIDIA OptiX) to the freshly rendered images to clean up sampling noise.
* **`create_pubfile_attr` (Attribute Create)**: Creates metadata attributes defining the paths and names of the files destined for publishing or review.
* **`filterbymain` (Filter by Expression)**: Uses an expression to filter out only the "main" or beauty passes, separating them from auxiliary AOVs that aren't needed for daily reviews.
* **`ala_ocioconv1`**: An **OpenColorIO Color Converter**. It converts the rendered images (usually linear EXRs) into a review-friendly color space (like sRGB or Rec.709) suitable for a QuickTime movie.
* **`partition_by_pass_per_context_main` (Partition by Attribute)**: Groups all the individual frames of a specific pass and context together into a single sequence batch.
* **`submit_for_review` (ALA SG Review)**: A ShotGrid integration node. It takes the processed frame sequence, likely compiles it into a movie file, and uploads it to ShotGrid as a new **Version** for dailies review.

## 4. Publishes (Right Branch)
This stream runs largely in parallel to manage the tracking and publishing of scene files, data caches, and final renders back into the studio database.

* **`alafetch1`**: Fetches external data or files needed specifically for the publishing pipeline.
* **`turret_cache_gen`**: Generates or cooks a specific cache file related to an asset (labeled "turret").
* **`publish_hip_file` (ShotGrid Publish)**: Publishes the current Houdini digital asset or `.hip` scene file to ShotGrid so the exact production state is saved and version-tracked.
* **`publish_vdbs` (ShotGrid Publish)**: Publishes any generated volumetric VDB data files (likely resulting from the simulation step) to ShotGrid.
* **`fetch_usd_rop_from_lops` (ROP Fetch)**: Triggers a USD ROP (`/obj/lopnet1/OUT_USD`) to export the final USD stage geometry or scene layout layer.
* **`publish_usd` (ShotGrid Publish)**: Registers and publishes that exported USD file into ShotGrid.
* **`partition_by_pass_per_context` (Partition by Attribute)**: Groups the render paths together so they can be published as cohesive image sequences rather than individual frames.
* **`copy_sg_sourcefile_attrs_to_renders` (Attribute Copy)**: Maps ShotGrid tracking data (like source version and source file attributes) onto the render tasks so the final images are correctly linked to the scene file that created them.
* **`publish_renders` (ShotGrid Publish)**: Publishes the final rendered image sequences to ShotGrid, marking them as official project assets.

## 5. Network Schedulers & End (Far Right & Bottom)

* **`localscheduler`**: Manages tasks that are set to run directly on your local workstation.
* **`alatractorscheduler1`**: A scheduler designed to dispatch heavy tasks (like simulations and renders) to a studio render farm running Pixar's **Tractor**.
* **`run_everything` (Merge)**: The final collector node. Because PDG evaluates from the bottom up, dirtying and cooking this single node forces the entire graph—simulating, rendering, reviewing, and publishing—to execute sequentially and automatically.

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
