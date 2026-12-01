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

in the tab, you can find the section 