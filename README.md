# Mobile Forward-Rendering Water <img align="right" width=128, height=128 src="https://github.com/Vaei/MobWater/blob/main/Resources/Icon128.png">

Pools, ponds, lakes, rivers, waterfalls and ocean for the mobile forward renderer, for realistic or stylized projects. Water shallows and foams at the bank, ripples behind anything moving through it, and lets characters wade and swim. Waves are a function of position and time, so a dedicated server computes the same surface the client draws and boats float at the same height on both.

UE5.8+

<!-- TODO(image): hero shot - a temple basin at dusk, a character stepping in, rings going out -->

## Setup

```
cd YourProject/Plugins
git clone git@github.com:Vaei/MobWater.git
git clone git@github.com:Vaei/GradientTool.git
```

MobWater needs [GradientTool](https://github.com/Vaei/GradientTool) for its colour ramps, and Unreal enables it for you.

1. Build, enable the plugin and restart. The project has to be a C++ project.
2. Click **Water > Set Up Water** on the level editor toolbar. It generates the materials and writes the project settings.
3. Drag a **Water Pool** out of the **Water** menu into a hollow.
4. Set **Extent** to the size of the hollow and **Depth** to how deep the water is.
5. Pick a **Look Preset** and click **Apply Look Preset**. The water grades from shallow to deep colour and moves in the viewport.

Your target platform needs scene depth in the translucent pass, because the bed, foam and caustics come from it. Set the preview platform to Android ES3.1 or PC D3D Mobile before tuning anything.

For characters, add a **Mob Water Interaction** component to the character and a **Mob Water Underwater** component to its camera. The [install page](https://vaei.github.io/MobWater/install.html) has the rest.

## Troubleshooting

**Nothing renders.** The shape has no material. `LogMobWater` names it. Run **Water > Set Up Water**.

**The water never moves.** The parameter collection was never written. `mob.Water.Debug` reports `collection none`. Run **Water > Set Up Water**.

**The settings are gone after a restart.** `Config/DefaultEngine.ini` was read-only when Set Up Water wrote it. Check it out and run Set Up Water again.

**The bed is flat everywhere, on device.** That platform doesn't give scene depth to the translucent pass.

**Water renders black.** An instance failed to compile, usually because a texture parameter's compression doesn't match its slot.

**Foam covers the water.** **Shore Foam Depth** is close to the water's real depth. It's meant to be a line at the bank.

**Scaling the actor doesn't resize the water.** Size water with **Extent**, never by scaling the actor.

More on the [troubleshooting page](https://vaei.github.io/MobWater/troubleshooting.html).

## Documentation

**[vaei.github.io/MobWater](https://vaei.github.io/MobWater/)**, or open [`docs/index.html`](docs/index.html) from a clone. It works straight off disk.

| | |
|---|---|
| [Install](https://vaei.github.io/MobWater/install.html) | Clone, set up, place a pool |
| [Bodies of water](https://vaei.github.io/MobWater/bodies.html) | Pool, lake, river or ocean, and which one a thing is |
| [Waves](https://vaei.github.io/MobWater/waves.html) | Gerstner, baked spectrum, and the clock they share |
| [Techniques](https://vaei.github.io/MobWater/techniques.html) | Depth, foam, refraction and exclusion, and when to use each |
| [Stylized](https://vaei.github.io/MobWater/stylized.html) / [Realistic](https://vaei.github.io/MobWater/realistic.html) | The two art directions, with numbers |
| [Surface](https://vaei.github.io/MobWater/surface.html), [Ripples](https://vaei.github.io/MobWater/ripples.html), [Exclusion](https://vaei.github.io/MobWater/exclusion.html), [Underwater](https://vaei.github.io/MobWater/underwater.html), [Waterfalls](https://vaei.github.io/MobWater/waterfalls.html) | Parameters |
| [Characters in it](https://vaei.github.io/MobWater/characters.html) | Wading, swimming, splashing |
| [Ships in it](https://vaei.github.io/MobWater/queries.html) | The CPU query and buoyancy |
| [Cost](https://vaei.github.io/MobWater/performance.html) | Fill cost and shader permutations |
| [Troubleshooting](https://vaei.github.io/MobWater/troubleshooting.html) | Symptom to cause |

For multiplayer, bind a synchronised clock as the water's time source so waves stay in phase across machines. [Non-destructive synced net clock](https://vorixo.github.io/devtricks/non-destructive-synced-net-clock/) describes one that works well.

To add your own material functions to the generated materials, name them in **Project Settings > Mob Water**. The generator wires them in each time it runs.

## Related

- [Mobile forward rendering guide](https://blog.daftsoftware.com/unreal-perf-maxing/), with a starter project.
- [MobMaterials](https://github.com/Vaei/MobMaterials): landscape, surface and foliage masters. The water wets them.
- [MobLights](https://github.com/Vaei/MobLights): local lights and fog for the same renderer.
- [MobFort](https://github.com/Vaei/MobFort): stylized unlit character masters.
- [ForwardRender](https://github.com/Vaei/ForwardRender): replaces the Hotpatch module from the guide above.
- [Tessendorf, *Simulating Ocean Water*](https://people.computing.clemson.edu/~jtessen/reports/papers_files/coursenotes2004.pdf): the spectrum `mob_water_spectrum.py` bakes.

## License

MIT. The documentation site bundles IBM Plex Sans and Mono under the SIL Open Font License 1.1.
