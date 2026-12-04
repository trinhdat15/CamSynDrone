# CamSynDrone v1.1 — decisions still required before public deposit

The pilot media and GT have been built and passed local validation. These are
deposit/administrative fields, not missing detector experiments:

1. **Repository destination:** provide the final Hugging Face/Zenodo or
   institutional URL and an upload credential scoped only to this release.
2. **Version DOI:** create the immutable version DOI and, if desired, a
   concept DOI for later CamSynDrone releases. Copy both into the manuscript
   and `public_release/release_metadata.json` after minting.
3. **Retention/contact:** record the repository retention policy, takedown
   contact and responsible data curator.
4. **Author metadata:** fill affiliations, corresponding-author email, CRediT
   roles, funding and declaration of interests.
5. **Attribution notice:** attach the exact upstream citation/licence text for
   ARD100, Anti-UAV300, FBD-SV-2024 and Anti-UAV410 supplied by the owner.

The release itself is deliberately limited to 16 media-verified episodes. It
does not claim that the 58,138 operational records are all media-complete, nor
that the source registry contains verified weather or day/night labels. A
larger release should receive a new version tag and a new checksum manifest.
