# CamSynDrone sprite provenance and license register

Audit date: 2026-12-04  
Scope: upstream sprite/dataset sources named by the project owner. This is a
provenance register, not legal advice. `NOASSERTION` means that the upstream
source checked here did not publish a data-specific SPDX license statement.

## Register

| Source used by CamSynDrone | Upstream evidence | SPDX status to record | What may be stated in CamSynDrone | Required attribution |
|---|---|---|---|---|
| ARD100 / YOLOMG | The official YOLOMG repository is marked GPL-3.0, contains ARD100 download information and dataset-generation code; the arXiv record says ARD100 has 100 videos and 202,467 frames and is released with the code. | `GPL-3.0-only` for the repository/code; **`NOASSERTION` for ARD100 data** unless the data owner supplies a separate license. | Do not label the ARD100 pixels/sprites GPL merely because the code repository is GPL. Record the project owner's permission as a separate attestation. | Guo, Hanqing; Lin, Xiuxiu; Zhao, Shiyu. “YOLOMG: Vision-based Drone-to-Drone Detection with Appearance and Pixel-Level Motion Fusion.” arXiv:2503.07115, 2025. Cite the official repository as the data/code source. |
| Anti-UAV300 | The official Anti-UAV repository states that the project is MIT and identifies Anti-UAV300 as the RGB+IR release. | `MIT` for the Anti-UAV project/code; **`NOASSERTION` for the data-specific scope** unless an upstream data notice confirms it. | Cite Anti-UAV300 as an upstream source and preserve the project's attribution/notice. Do not infer that every downloaded image has the code license. | Zhao et al., “Evidential Detection and Tracking Collaboration: New Problem, Benchmark and Algorithm for Robust Anti-UAV System,” arXiv:2306.15767, 2023; and the official Anti-UAV repository. |
| Anti-UAV410 | The dedicated official repository documents 410 videos, over 438K boxes, and gives the Huang et al. citation. No data license file or SPDX declaration was visible in that repository audit. | **`NOASSERTION`**. Do not inherit MIT from the separate ZhaoJ9014 project automatically. | The user's project-owner attestation may authorize this derivative use, but the release package must retain source attribution and the attestation. | Huang, Bo; Li, Jianan; Chen, Junjie; Wang, Gang; Zhao, Jian; Xu, Tingfa. “Anti-UAV410: A Thermal Infrared Benchmark and Customized Scheme for Tracking Drones in the Wild.” IEEE TPAMI (2023/2024 record), DOI: 10.1109/TPAMI.2023.3335338; official Anti-UAV410 repository. |
| FBD-SV-2024 bird sprites | The official repository describes 483 clips and 28,694 frames, provides the Sun et al. citation and asks rights questions to be directed to the dataset contact. No explicit SPDX/data license was visible in the repository audit. | **`NOASSERTION`**. | Keep the project-owner permission/derivative-use attestation in the release provenance. Do not label the bird pixels CC-BY or MIT without an upstream statement. | Sun, Zi-Wei; Hua, Ze-Xi; Li, Heng-Chao; Qi, Zhi-Peng; Li, Xiang; Li, Yan; Zhang, Jin-Chi. “FBD-SV-2024: Flying Bird Object Detection Dataset in Surveillance Video.” Scientific Data 12, 530 (2025), DOI: 10.1038/s41597-025-04872-6; official repository. |

## CamSynDrone release rule

The project owner has confirmed permission to use the four upstream sources in
the derivative dataset. That closes the project-level permission decision, but
does not change the upstream SPDX values above. The public release should ship:

1. `SOURCE_ATTRIBUTIONS.md` with the citations and URLs above;
2. `UPSTREAM_PERMISSION_ATTESTATION.md` signed/dated by the project owner;
3. a separate license for the CamSynDrone-created annotations, manifests and
   rendered derivative files, chosen by the owner (for example, CC BY 4.0 only
   if the owner confirms that this scope is legally permitted);
4. a clear statement that upstream licenses apply to upstream material and do
   not automatically transfer to source Camera 3 footage or the complete
   derivative package.

Until the owner chooses the derivative-package license, record the package
license as `LicenseRef-CamSynDrone-Pending-Owner-Decision`, not as a guessed
SPDX identifier. The generator code remains excluded from the public package,
as requested.

## Checked sources

- YOLOMG repository: <https://github.com/Irisky123/YOLOMG>
- YOLOMG paper record: <https://arxiv.org/abs/2503.07115>
- Anti-UAV official repository: <https://github.com/ZhaoJ9014/Anti-UAV>
- Anti-UAV v3 paper record: <https://arxiv.org/abs/2306.15767>
- Anti-UAV410 official repository: <https://github.com/HwangBo94/Anti-UAV410>
- Anti-UAV410 bibliographic record: <https://pubmed.ncbi.nlm.nih.gov/37991906/>
- FBD-SV-2024 official repository: <https://github.com/Ziwei89/FBD-SV-2024_github>
- FBD-SV-2024 paper: <https://doi.org/10.1038/s41597-025-04872-6>
