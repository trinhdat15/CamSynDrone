# CamSynDrone blocker closure — 2026-12-04

This record captures the decisions and evidence available after the owner
instructions. It does not publish data, create a repository, or change a
production camera.

## Decision table

| Blocker | Decision/evidence now | Release status |
|---|---|---|
| Fixed timestamp OSD | A derived copy of all 104 episodes was re-encoded with a fixed top-left blur (`800×100` pixels). Original package is unchanged; 104/104 episodes pass operational checks and 425/425 checksum entries pass. | **Conditional**. The ROI intersects GT in 3,258 records across 61 episodes, so this is a usable redacted development/train candidate, not the clean canonical release. Disable OSD and regenerate for canonical data. |
| Background rights | Owner attestation: backgrounds may be used in the derivative dataset. | **Closed at project-decision level**; retain the attestation and source provenance in the release package. |
| Independent split | Owner plans at least four additional camera angles, giving a target of six site/camera/background groups. | **Pending evidence**. Current 104-episode package has one group (`site_block_01`) and only `train`; the 3,931 pHash pairs are not three sites. |
| Duplicate disposition | Exact scenario, trajectory-signature and semantic-key collisions: 0. pHash candidates sharing any of those keys: 0. | **Retain all 104**; remove 0. Repeat group-aware audit after the six-group merge. |
| Weather/day/night | Explicitly deferred by owner. | **Out of current scope**; do not claim coverage until measured and labelled. |
| Sprite attribution | Register created in `SPRITE_LICENSE_REGISTER.md`. ARD100/FBD-SV/Anti-UAV410 data-specific SPDX values remain `NOASSERTION` where upstream did not publish a data license. | **Permission confirmed by owner; attribution/attestation still required**. |
| Canonical release | Planned six groups: two historical groups plus four new Cam2 groups. | **Not yet canonical**. The historical two groups and four new manifests must be reconciled and hashed before a release version can be named. |
| DOI/retention/repository | Recommended split: GitHub for documentation/demo, Hugging Face for public dataset exploration, Zenodo for immutable archive and DOI. | **Pending owner accounts, release license and final manifest**. |
| Author/COI/funding | Owner deferred these fields. | **Not blocking this audit; required before journal submission**. |

## Redaction artifact

- Derived package: the 104-episode redacted development copy in the internal
  audit archive.
- Validation: the corresponding checksum and frame-alignment audit record.
- Redaction implementation: withheld from the public dataset package.
- Public-staging copy with site/path/wall-clock metadata removed and
  manifest hashes recomputed:
  `../camsyndrone_public_staging_20261204__v3__redacted_104/`

The source package was never overwritten. Blur hides the fixed OSD; it cannot
recover pixels that were behind the burned-in text. The public-staging copy
also removes RTSP URLs, absolute paths, camera/site identifiers and build
wall-clock fields, retaining only relative PTS. For later generation, the
preferred setting is to disable the OSD in the camera before capture.

## Duplicate rule for the six-group merge

1. Require each episode to carry immutable `group_id`, `camera_angle_id`,
   `background_capture_id`, `scenario_sha256`, `seed`, `family`, and
   `difficulty`.
2. Recompute exact video hashes and fixed-relative-time pHashes.
3. Treat exact content/group overlap as a release blocker; treat crop/re-encode
   and pHash similarity as manual-review candidates, never automatic deletion.
4. Keep a row for every candidate with `keep`, `exclude_exact_duplicate`, or
   `keep_as_hard_negative` plus a reason and reviewer.
5. Assign complete groups to split roles; never distribute the same background
   capture across train/validation/test.

## Canonical release gate

The six-group release can be frozen only when the merged manifest has:

- one version and one immutable episode inventory;
- no unresolved exact duplicate or cross-split group overlap;
- a complete annotation schema and checksum file;
- owner rights/attribution records for backgrounds and sprites;
- OSD decision documented (preferably OSD disabled at capture);
- public package license selected for CamSynDrone-created derivatives;
- a storage/DOI record and retention/takedown contact.

The weather/day/night axes may remain absent from this release, but the paper
must say that these attributes were not used as a canonical filtering axis.
