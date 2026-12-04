# V11 scope and evidence

## Confirmed for this pilot

- 16/16 selected records returned an HTTP-200 archived `camera.h264` source before download.
- Every public video was regenerated from its local H.264 source at 2592×1944 with fixed native pose and `zoom=1.0`.
- Every output frame has a renderer-emitted GT record; validation checks line/frame count and finite boxes.
- Source metadata, raw camera files, internal URLs and wall-clock timestamps are not copied to `public_release`.

## Not claimed

- The pilot is not the full 13,090-row metadata core or the 58,138-row operational registry.
- RGB/IR is not a certified day/night/weather label; weather is unverified.
- No detector, tracker, Zoom controller or Reacquisition module is run.
- No building-geometry occlusion claim is made.
- A media duplicate audit across the entire registry is not run.

## Why historical HIL GT is not reused

Historical HIL records include an ePTZ configuration with `zmax=4.05`; their GT is not reused for this release. The pilot replays the recorded RTSP background and emits new GT from a fixed full-frame pose with `zoom=1.0`, removing zoom-policy leakage from the video/GT contract.
