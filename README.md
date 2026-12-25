# Cinema8 showcase assets

Covers, 3D models and pictures used by the interactive video examples made in Cinema8.

| Folder | What is in it |
|---|---|
| `covers/examples/<category>/` | One cover for each showcase example, taken from its opening frame |
| `covers/course-…`, `covers/onboarding-…`, `covers/training-…` | Covers for the courses, the onboarding videos and the trainings |
| `models/disc-brake/` | `brake.glb`, the disc brake model with its animation and worn-part looks, its pictures in `textures/`, and `studio.hdr`, the light it is shown in |
| `images/disc-brake/` | The picture shown while the model loads, and the part pictures for the building step |

## Using a file in Cinema8

Open the file here, choose **Raw** and copy the address. For the model it is:

```
https://raw.githubusercontent.com/yuceltaskin/cinema8-showcase-assets/main/models/disc-brake/brake.glb
```

Paste it into the model link of the 3D Model Viewer widget.

Keep the `textures` folder next to the model. The Cinema8 player does not load pictures packed inside a GLB, so they are separate files here.

## The disc brake model

- Units are metres, y is up, and the brake turns around the x axis.
- One animation, `lesson`: 0 to 3 s it comes apart, 10 to 15 s it is put back together one part a second, 20 to 22 s the pads close in the cut-away.
- Material variants for worn parts: `disc`, `pads`, `caliper`, `piston`, `carrier`, `pins`. `new` is the clean brake.

Covers are 1280 x 720 JPG files. The companies in the examples are invented.
