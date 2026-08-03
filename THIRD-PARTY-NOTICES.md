# VaultIndex Third-Party Notices

This file summarises third-party components that are shipped with, or materially
used by, the VaultIndex Beta QPKG. It is provided for attribution and licence
notice purposes. If a component includes its own licence file or metadata inside
the packaged Python environment, those original terms continue to apply.

VaultIndex application code is covered by the VaultIndex Beta Evaluation Licence
during the private Beta. Third-party components remain under their own licences.

## Models

| Component | Version / file | Source | Licence |
|---|---|---|---|
| YuNet face detector | `face_detection_yunet_2023mar.onnx` | OpenCV Zoo, `models/face_detection_yunet` | MIT |
| AuraFace-v1 face embedder | `auraface_glintr100.onnx` | `fal/AuraFace-v1` on Hugging Face | Apache-2.0 |

The project deliberately excludes InsightFace model packs such as SCRFD,
buffalo_l, buffalo_s and antelopev2 from the distributable QPKG because their
pretrained weights are not suitable for this distribution path.

## Packaged runtime and Python dependencies

The QPKG bundles a standalone CPython runtime and pinned Python dependencies from
`packaging/qnap/requirements-bundle.txt`.

| Component | Pinned Beta bundle version | Licence / notice class |
|---|---:|---|
| CPython standalone runtime | Python 3.11 series | Python Software Foundation Licence |
| Pillow | 10.4.0 | HPND / MIT-CMU style |
| pillow-heif | 0.18.0 | BSD-3-Clause |
| libheif used by pillow-heif wheels | bundled library dependency | LGPL-3.0-or-later notice class; preserve relinking/replacement rights for the library component |
| NumPy | 1.26.4 | BSD-3-Clause |
| ONNX Runtime | 1.16.3 | MIT |
| OpenCV Python headless / OpenCV | 4.10.0.84 | opencv-python wrapper MIT; OpenCV Apache-2.0; bundled FFmpeg LGPL-2.1 notice class |
| FastAPI | 0.139.2 | MIT |
| Starlette | transitive FastAPI dependency | BSD-3-Clause |
| Uvicorn | 0.51.0 | BSD-3-Clause |
| Jinja2 | 3.1.6 | BSD-3-Clause |
| MarkupSafe | transitive Jinja2 dependency | BSD-3-Clause |
| Pydantic / pydantic-core | transitive FastAPI dependency | MIT |
| AnyIO | transitive Starlette dependency | MIT |
| Click / h11 | transitive Uvicorn dependencies | BSD-3-Clause / MIT |
| flatbuffers, packaging, protobuf, sympy, humanfriendly, coloredlogs | transitive ONNX Runtime dependencies | permissive open-source licences; see packaged distribution metadata |

## Licence compatibility notes

- MIT, Apache-2.0, BSD-3-Clause and Python Software Foundation Licence components
  permit redistribution when their copyright and licence notices are preserved.
- LGPL-class bundled library components are not relicensed by VaultIndex. The
  Beta licence restrictions apply to VaultIndex application code only and are not
  intended to restrict rights that recipients have under LGPL-covered library
  components.
- VaultIndex does not claim ownership of third-party software, models, runtime
  components, or their trademarks.

## Upstream references

- YuNet / OpenCV Zoo:
  https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet
- AuraFace-v1:
  https://huggingface.co/fal/AuraFace-v1
- Python:
  https://www.python.org/
- Pillow:
  https://python-pillow.org/
- pillow-heif:
  https://github.com/bigcat88/pillow_heif
- NumPy:
  https://numpy.org/
- ONNX Runtime:
  https://onnxruntime.ai/
- OpenCV Python wheels:
  https://github.com/opencv/opencv-python
- FastAPI:
  https://fastapi.tiangolo.com/
- Starlette:
  https://www.starlette.io/
- Uvicorn:
  https://www.uvicorn.org/
- Jinja2:
  https://palletsprojects.com/p/jinja/
