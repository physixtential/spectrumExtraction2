# Ocean spectrum extraction, the plan

`PLAN.md` describes solving the camera and the ocean spectrum together until the drawn sea matches the plate. The tool that does this was built
in the repository [spectrumExtraction](https://github.com/physixtential/spectrumExtraction) (private), branch `claude/next-2027`. Work continues
there; nothing needs to be built here.

| In the plan | In the tool |
|---|---|
| Lens, distortion, frame rate as fixed inputs | yes |
| Pitch and roll from the horizon | found by itself, no line to draw |
| Camera height between bounds | found from the speed of the waves, or given |
| Shaking camera | yes, by following the horizon |
| Travelling camera | not yet: needs its track as an input |
| Mattes | a black and white picture, `--mask` |
| Whitewater and optical flow | not used: brightness alone was enough |
| Native Houdini nodes | an ordinary Ocean Spectrum node with the recovered numbers in it |
| Wind, fetch and spread as readable numbers | in `sea.json` |
| Horizon tool and mattes inside a digital asset | not built |
