Animations in CTR are stored as a pre-baked static set of frames, treated by the game as a [flip book](https://en.wikipedia.org/wiki/Flip_book) (like GIF animation). While you can interpret each frame as an animation keyframe, most likely they do not correspond to the source key frames, being just a quantization of the final animation sequence. Game engine also implements built-in interpolation - if animation is flagged as interpolated, game will generate additional transitional frames, effectively doubling the amount of available data.

## Kart animations
Every kart model includes 4 pre-baked animations (as seen in final versions of the game, betas may differ):
* **turn** - character leans from left to right, 21 frames. Frame 10 represents the idle driver stance, as seen at the starting line.
* **reverse** - character looks behind, 4 frames, interpolated.
* **bump** - character hits the wall, 8 frames, interpolated.
* **jump** - character jumps, 4 frames.

## Scripted animations
In many cases, what you see in the game is a clever mix of pre-baked sequences blended with scaling/rotation/vertex color manipulation. For example, a "burn out" animation:
* the kart starts spinning covered in soot
* once it stops, the character shakes the soot off

What really happens is the game disables player's inputs, paints vertex colors black, then keeps changing kart rotation for a few spins. Once this is done, it wobbles between a few turn animation frames to emulate shaking and removes black vertex color effect. Then it enables controls again and you're ready to keep going.

## Compression notes
Animations can be either raw or compressed. Raw frames store straight up sets of XYZ coordinates, while compressed frames used Naughty Dog's in-house delta compression to minimize RAM usage.

This compression format is straight up Crash Bandicoot 2 algorithm, recycled for the new engine. Here's [the original Crash 2 reference doc by warenhuis](https://github.com/warenhuis/Crash-Bandicoot-2-Modelexport/blob/master/Crash%20Bandicoot%202%20and%203%20Model%20Entry.pdf) (last section of it) from [Crash Bandicoot 2 Modelexport repo](https://github.com/warenhuis/Crash-Bandicoot-2-Modelexport) for the reference.

## Interpolation notes
While it might be tempting to implement simple linear interpolation between frames, possibly using some smoothing formulas, it is important to remember the original game data is a bit "noisy", due to quantization in both time and space, since it truncates the values to 8 bit range, leaving only 256 distinct values per axis.

Here's our source curve (represents a position change in time by some axis):

![01_source_anim](https://github.com/CTR-tools/CTR-tools/assets/13422696/d94987a7-2391-41d7-8e3a-7131762a093c)

First we quantize it in time (vertical line is a single frame):

![02_quantized_anim](https://github.com/CTR-tools/CTR-tools/assets/13422696/4edb3777-4096-4755-848d-928120048fb6)

If we approximate that using linear interpolation, we still get something close to the original curve:

![03_linear_approx](https://github.com/CTR-tools/CTR-tools/assets/13422696/31ad6de9-c43a-4c78-969e-f6dcd7f26307)

However, the position itself is quantized in space too (vertically):

![04_quantized_2x](https://github.com/CTR-tools/CTR-tools/assets/13422696/0c1d7a3c-7cb8-4dce-876a-097b38e56301)

Now, since our source data is of lower resolution, linear interpolation works much worse:

![05_linear_2x](https://github.com/CTR-tools/CTR-tools/assets/13422696/b7dceec9-f8a4-4f07-a7b1-f1ab522de1e4)

Here's the comparison of linear interpolation with and without vertical quantization:

![06_comparison](https://github.com/CTR-tools/CTR-tools/assets/13422696/f4510a11-07ce-4dbc-ab97-f2c7a0dee207)

## Solutions
By now, if you think that this is similar to native PSX wobble, you are correct. But unfortunately it is not possible to apply same restoration techniques like PGXP (it makes sure that no truncation errors were introduced by the hardware). But in this case, the source data is already truncated, so the introduced mistake is already there.

Due to this truncation, because every vertex is interpolated separately, naive frame interpolation is known to cause a significant wobble effect on static meshes. This effect can be noticed in Quake source ports as well, since it used somewhat similar animation compression principles, hence resulted in similarly looking visual artifacts.

https://www.reddit.com/r/AskGames/comments/5zb9eb/quake_2_has_some_really_wobbly_weapon_models/

It is possible to somewhat approximate the original curve using Fourier series (Signal Reconstruction from Quantized Noisy Samples).
* https://en.wikipedia.org/wiki/Fourier_series
* https://arxiv.org/pdf/2201.03114

## Modern rendering
Naughty Dog rendering approach can be adapted to modern pipelines using technique currently known as Vertex Animation Texture (VAT). The idea is to write each frame relative delta difference as color to texture.

https://stoyan3d.wordpress.com/2021/07/23/vertex-animation-texture-vat/