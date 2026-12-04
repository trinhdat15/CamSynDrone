# CamSynDrone

Public-facing documentation and release metadata for the CamSynDrone temporal
video + frame-level ground-truth dataset.

## Current paper/release target

The repository currently describes the media-verified pilot:

`CamSynDrone-v1.1-video-gt-pilot16`

- 16 episodes;
- native `2592×1944`, nominal `25 FPS` H.264 video;
- frame-level synthetic GT and trajectory records;
- 20,562 decoded frames and 24,687 target records;
- fixed native `1×` rendering; no Zoom/ePTZ or Reacquisition claim.

The six-group canonical release is a later version. This repository must not
be read as evidence that the current pilot is the final multi-site benchmark.

## Repository layout

- `paper/` — Data in Brief manuscript and evidence boundaries;
- `release/` — public schema, manifests, license and validation documents;
- `audit/` — blocker closure, sprite provenance and repository/DOI guidance.

The generated videos are not stored in this Git repository. The media package
will be deposited separately on Hugging Face and Zenodo after the final release
license, six-group split and metadata review are complete.

## Safety boundary

Do not commit RTSP URLs, source recordings, camera/site configuration,
absolute deployment paths, internal IDs, renderer code, credentials or raw
research workspaces. The pilot paper reports synthetic/audit-only evidence and
does not claim detector-in-loop accuracy, real-world generalisation, Zoom
improvement or autonomous Reacquisition.

## Citation

Use the release tag and DOI once deposited. Until then, cite the manuscript as
an internal pilot draft and do not invent a DOI.
