# Unity Profiler

## How to optimize

There is a huge variety of things that can cause performance issues. An important
thing to understand is the idea of a bottleneck, the thing that is limiting 
how fast the code executes.

Many systems have potential to be the bottleneck:

- CPU
    - Physics
    - GetComponent being called a lot of times every frame.
    - Shader Compilation
    - File IO
    - Large Memory footprints
    - Loading Assets
    - Etc.
- GPU
    - You are drawing too much (unlikely)
    - You are making too many draw calls (surprisingly likely)
    - High overdraw (having to recompute pixel color more than once per pixel)
    - Inefficient texture formats (More expensive texture sampling)

<p style="font-size: 10pt"> overdraw matters a lot *when* computing a pixel color is expensive, but is less significant when pixel colors depend on a single texture sample </p>

<p style="font-size: 10pt"> note: larger memory footprints typically correlate with poorer performance too,
the effect of large memory footprints is nuanced, and also require profiling.
</p>

## How to find it

The unity profiler can be found under the tab Window > Analysis > Profiler

Alternatively, pressing Ctrl + 7 will open the tab.

https://docs.unity.com/en-us/engine/6000.0/manual/analysis/profiler/window-navigating

## How to Use

**By default, the module for GPU is not enabled**, if you suspect the issue may be
related to GPU, be sure to enable this module.
the profiler modules are in a dropdown on the top of the profiler menu.

You can click this, and enable/disable modules as needed.

By default, there's a dropdown set to play mode, this records on playing.
you can choose to switch to profiling edit mode by clicking this dropdown.

it could be helpful to have a comparison for when a change is made, to make this easier,
you can either save the unity profiler data to open later.

however, if you just want to quickly compare, there's an easier way, you can disable
**"clear on play"** so you can keep the previous profiler data in the current session
from the last play.

## How to interpret outputs

Each profiler module has a key for what each color means, refer to that,

the graphs typically have a key, and hovering over it could show you the amount that
each item takes up on the frame you are hovering.

for example, we can see here in this image below that the physics is taking up a large part of the frametime.
in this case, I had 400 nav agents without collision in the scene, and then added rigidbodies to all of them

one of the very common ways that we incur performance costs is from these abstractions, such as rigidbodies,
which obscures the fact that they are doing a lot of computation to perform their intended function. the profiler can help you
recognize these hidden costs and address them as appropriate.

*tip: you can disable the "clear on play" setting for the profiler data to carry over between plays
this can be a quick and dirty way to get a side-by-side comparison.*

<img width="618" height="243" alt="rigidbodies_case_study" src="https://github.com/user-attachments/assets/49d01309-38f5-4b30-b95c-894a7377c3b6" />

Once you set your cursor to a certain frame you can also use the heiarchy view in the section below to
display thing in order of the most time spent on this frame, which could show you what to prioritize
if the basic graph is not detailed enough.

<img width="600" height="258" alt="profiler_hiearchy" src="https://github.com/user-attachments/assets/7e4c36d8-c528-43b0-be56-01d8a7c55f0e" />

## NOTE:

However, the unity profiler is only a *single* tool in your toolkit, since this echoes
is interested in primarily web builds, we can use the browser's profiler tool too to
profile performance on our target platform.

In general, the idea of running on our target platform and collecting data with a tool
built for that platform is useful outside of web too, save for the fact the tools are 
different.

## Read More & Learn More

### Link To Presentation

[Presentation on Performance (Google Slides)](https://docs.google.com/presentation/d/1CQqPodreGpRFKgnF9ON20zh3AveX5AvKSpoM_S1eWP8/edit?usp=sharing)

### Firefox Profiler

[Read the Docs At: https://profiler.firefox.com/docs/#/](https://profiler.firefox.com/docs/#/)

### What is a Material

Materials are settings for a shader that unity uses to draw stuff.

### Shader Compilation

Primarily related to 3d, BUT BY NO MEANS EXCLUSIVELY. This typically manifests
in hard to recreate frame stutters.

effectively, shaders need to compiled on the target user's device since we have
no idea what hardware they are running it on, and the resulting shader code will 
depend on hardware, driver version, etc.

each shader can actually translate to many *permutations* of the original effect.
The shader program does branching during compile time, this is generally because
branching once the code is running on the GPU is costly, and generally shouldn't be
used unless needed. 

[Someone else dealing with shader compilation in Godot](https://www.youtube.com/watch?v=oG-H-IfXUqI&t=437s)

For unity, prewarming a ShaderVariantCollection that is accurate to gameplay could help.
however, there's no guarentee this will get all of the shaders, particle effects are
an especially likely cause for this issue.

From my research, there is seemingly not much of a way to get this right outside of
covering the screen and then playing the particle effects with the settings that will be
used in game to force this compilation to happend preemptively.
