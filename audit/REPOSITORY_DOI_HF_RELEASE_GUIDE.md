# CamSynDrone repository, DOI and demo release guide

This guide separates three jobs so that source code, public data and archival
identity are not mixed.

## Recommended layout

| Service | Contents | Visibility |
|---|---|---|
| GitHub `CamSynDrone` | README, data dictionary, schema, citation, release notes, audit scripts that are allowed to be public, and demo source | Public only after the owner confirms the code subset; **do not upload the generator code or internal URLs** |
| Hugging Face dataset repo | Public CamSynDrone release package, manifests, GT, low-resolution samples and dataset card; optionally a small gated/private staging repo first | Public or gated according to the release decision |
| Hugging Face Space | Small HTML/Gradio demo that loads a few approved samples and draws GT; no RTSP, credentials, camera paths or generator | Public demo, or private until the dataset card is approved |
| Zenodo | Immutable archival ZIP/shards plus manifest, schema, license and citation metadata | Public at publication; restricted/embargoed is possible during review |

## GitHub (documentation and permitted demo source)

The user must authenticate an account or organization that owns the repository;
I cannot create or push a remote repository without that authenticated owner
context. GitHub's official quickstart supports `gh repo create` and explicit
`--public`/`--private` visibility.

```bash
gh auth login
gh repo create <OWNER>/CamSynDrone --public --source <LOCAL_DOC_REPO> --remote origin
git lfs install                         # only if large permitted files are needed
git lfs track '*.mp4' '*.zip' '*.jsonl'
git add .gitattributes README.md CITATION.cff LICENSE DATA_CARD.md
git commit -m 'Initial CamSynDrone release documentation'
git push -u origin main
```

Do not commit credentials, RTSP URLs, private camera/site names, raw OSD
footage, or the generator source. If a file is large, prefer HF/Zenodo rather
than turning GitHub into the media archive.

## Hugging Face dataset and demo

Create a dataset repository only after choosing its final visibility and
derivative-data license. The current CLI is `hf`; the official guide documents
`hf auth login`, `hf upload` and resumable folder uploads.

```bash
python3 -m pip install --user -U huggingface_hub
hf auth login
hf repo create <OWNER>/CamSynDrone --repo-type dataset --private

# Stage only the approved public package. Do not point this at the whole workspace.
hf upload <OWNER>/CamSynDrone ./CamSynDrone_public_release . --repo-type dataset
```

The staged directory should contain only:

```text
README.md                 # dataset card: task, provenance, limitations, license
dataset_manifest.csv      # immutable release inventory and split/group fields
split_manifest.csv
annotations/              # GT only
videos/                   # approved synthetic/native-first videos
checksums.sha256
SOURCE_ATTRIBUTIONS.md
UPSTREAM_PERMISSION_ATTESTATION.md
```

For a large directory, use the documented folder upload; if interrupted, rerun
the same command. Verify the Dataset Viewer and load at least one sample after
upload. The Space demo should read only from the public dataset repo, show a
video/frame, GT box, `site_group`/`split`, and a provenance disclaimer. It must
not expose the generator, internal website, RTSP stream, camera model, physical
site or capture timestamp.

## Zenodo DOI and retention

Zenodo is the archival record, not the interactive demo. Create a draft, upload
one or a small number of ZIP/shard files plus the manifest and license, fill
creators/description/keywords, select the final derivative-data license, and
publish only after review. Zenodo assigns a DOI on publication; a new version
gets a new version DOI while the concept DOI points to the record family.

```text
New upload → add CamSynDrone release ZIP/shards → metadata → save draft
→ preview/check files and license → publish → record version DOI
```

Use a separate release version for every changed manifest, split, annotation or
video set. Never silently replace files in a published record. Record a
retention/takedown contact in the README and keep the local checksums and DOI
metadata in the GitHub release note.

## Required owner inputs before upload

1. Final six-group merged manifest and split freeze.
2. Chosen license for CamSynDrone-created derivatives.
3. Dated upstream-permission attestation and sprite citations.
4. Confirmation that camera OSD was disabled for canonical capture, or explicit
   acceptance that the 104-episode blurred package is a non-canonical release.
5. GitHub owner/org, Hugging Face owner and Zenodo account/community. Do not
   send access tokens or passwords in chat; authenticate interactively.
6. Retention/takedown contact and policy for replacing a release (new version,
   not overwrite).

## Official documentation

- GitHub repository quickstart: <https://docs.github.com/en/repositories/creating-and-managing-repositories/quickstart-for-repositories>
- Hugging Face upload guide: <https://huggingface.co/docs/huggingface_hub/main/guides/upload>
- Hugging Face CLI: <https://huggingface.co/docs/huggingface_hub/main/en/guides/cli>
- Zenodo quick start: <https://help.zenodo.org/docs/get-started/quickstart/>
- Zenodo DOI: <https://help.zenodo.org/docs/deposit/describe-records/reserve-doi/>
- Zenodo records and versions: <https://help.zenodo.org/docs/deposit/about-records/>
- Zenodo file limits/preparation: <https://help.zenodo.org/docs/deposit/manage-files/>
