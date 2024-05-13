Animations in CTR are stored as a pre-baked static set of frames, played in-game as a [flip book](https://en.wikipedia.org/wiki/Flip_book). While you can interpret each frame as an animation keyframe, most likely they do not correspond to the source key frames, being just a quantization of the final animation.

## Compression notes
Animations can be either raw or compressed. Raw frames store straight up sets of XYZ coordinates, while compressed frames used Naughty Dog's in-house delta compression to minimize RAM usage.

This compression format is straight up Crash Bandicoot 2 compression algorithm, recycled for the new engine. Here's [the original Crash 2 reference doc by warenhuis](https://github.com/warenhuis/Crash-Bandicoot-2-Modelexport/blob/master/Crash%20Bandicoot%202%20and%203%20Model%20Entry.pdf) (last section of it) from [Crash Bandicoot 2 Modelexport repo](https://github.com/warenhuis/Crash-Bandicoot-2-Modelexport) for the reference.

## Interpolation notes
While it might be tempting to implement simple linear interpolation between frames, possibly using some smoothing formulas, it is important to remember the original game data is a bit "noisy", due to added quantization.

Here's our source curve (represents a position change in time by some axis):

![01_source_anim](https://github.com/CTR-tools/CTR-tools/assets/13422696/d94987a7-2391-41d7-8e3a-7131762a093c)

First we quantize it in time (vertical line is a single frame):

![02_quantized_anim](https://github.com/CTR-tools/CTR-tools/assets/13422696/4edb3777-4096-4755-848d-928120048fb6)

If we approximate that using linear interpolation, we still get something close to the original curve:

![03_linear_approx](https://github.com/CTR-tools/CTR-tools/assets/13422696/31ad6de9-c43a-4c78-969e-f6dcd7f26307)

However, the position itself is quantized too (vertically) - 1 byte per value, which means only 256 distinct values available:

![04_quantized_2x](https://github.com/CTR-tools/CTR-tools/assets/13422696/0c1d7a3c-7cb8-4dce-876a-097b38e56301)

Now, since our source data is of lower resolution, linear interpolation works much worse, actually increasing the error in some places:

![05_linear_2x](https://github.com/CTR-tools/CTR-tools/assets/13422696/b7dceec9-f8a4-4f07-a7b1-f1ab522de1e4)

Here's the comparison of linear interpolation with and without vertical quantization:

![06_comparison](https://github.com/CTR-tools/CTR-tools/assets/13422696/f4510a11-07ce-4dbc-ab97-f2c7a0dee207)

# Solutions
To solve this fundamental problem it is common to use Fourier series (Signal Reconstruction from Quantized Noisy Samples).
* https://en.wikipedia.org/wiki/Fourier_series
* https://arxiv.org/pdf/2201.03114