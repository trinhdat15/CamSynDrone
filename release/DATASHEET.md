# CamSynDrone CamSynDrone-v1.1-video-gt-pilot16 datasheet

- **Unit:** temporal synthetic episode.
- **Records:** 16 videos, 20562 decoded frames and 24687 target records.
- **Video:** H.264, 2592×1944, nominal 25 FPS.
- **Labels:** frame index, episode-relative time, target kind/id, native `bbox_xywh_native`, visibility, in-view and synthetic flag.
- **Scenario:** trajectory family, difficulty, release-local seed, target trajectory samples and visibility sequence.
- **Modality:** RGB or IR proxy; not a certified illumination/weather label.
- **Occlusion:** scenario/renderer visibility semantics; scripted disappearance is not geometry-validated building occlusion.
- **Zoom:** fixed native 1×; no ePTZ crop or optical zoom.
- **Intended use:** temporal GT inspection, parser/protocol tests and split-aware development.
- **Limitations:** no detector/tracker output, no autonomous Reacquisition evaluation, no structured weather and no claim of real-data improvement.
