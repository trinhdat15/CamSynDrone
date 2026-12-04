# CamSynDrone CamSynDrone-v1.1-video-gt-pilot16

This describes a **video + frame-level synthetic ground-truth pilot** with 16 episodes, 20562 decoded frames and 24687 renderer target records. The episodes use two anonymous camera-view groups and 16 anonymous background/modality groups. This GitHub repository contains the release metadata and documentation; the video/annotation files listed below are distributed through the external data deposit, not committed to Git.

## Scope

- Backgrounds are archived frames from the project HIL path over the main camera RTSP stream; internal endpoints, raw camera files and wall-clock timestamps are not released.
- Source frames are decoded at 2592×1944, a fixed top-left timestamp region is blurred, and the existing `sim_inject` compositor inserts targets on the native frame.
- The public build fixes the pose at `z=1.0`: no ePTZ crop, optical zoom, detector, tracker or Reacquisition module is run.
- GT is emitted directly by the renderer call: target identity, kind, native bbox, visibility, in-view and synthetic flags.
- RGB/IR is a pipeline modality proxy. The source registry has no structured weather field; `weather` is `unverified_no_structured_field`.

## Layout

```text
public_release/
├── dataset_manifest.csv
├── split_manifest.csv
├── release_metadata.json
├── schema.json
├── checksums.sha256
├── DATASHEET.md
├── LICENSES_AND_ATTRIBUTIONS.md
└── episodes/CSDV11-xxxx/
    ├── video.mp4
    ├── annotations.jsonl
    ├── scenario.json
    └── episode_metadata.json
```

Run the release validator against a downloaded external package to reproduce validation. The checksum file covers that package. This is not a detector-in-loop or real-data performance benchmark.
