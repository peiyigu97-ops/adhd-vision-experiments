# ADHD Glasses · Wearable Vision & Form Iteration

![status: bench feasibility](assets/badge-status.svg)
![eligible static frames: 53/61 (86.9%)](assets/badge-frames.svg)
![camera routes: 2](assets/badge-cameras.svg)
![detector approaches: 4](assets/badge-detectors.svg)
![platform: ESP32 | Windows | PyTorch](assets/badge-platform.svg)
[![License: MIT](assets/badge-license.svg)](LICENSE)

**A wearable interaction and industrial-design research lineage by Peiyi Gu (2026).**  
The project began with attention-support experiments using gaze and computer vision, then developed the eyewear form through **GAZE**, the glasses component of a later CAP mobile-work product-system design course. The two stages share a hardware/form exploration, while their specific application scenarios and evidence remain distinct: PC-tethered computer-vision feasibility versus CAD, rendering and interaction-design studies.

![Latest GAZE second-generation smart-glasses form, rendered from the developed design](assets/gaze-form-gen2.jpg)
*December 2026 GAZE form iteration — CAD/CMF rendering of the transparent frame and integrated components, not an assembled or clinically validated wearable.*

[Research question](#research-question) · [Prototype in action](#prototype-in-action) · [Form evolution](#form-evolution-from-attention-support-to-gaze) · [Evidence](#what-the-experiments-show) · [Technical trail](#technical-trail) · [Reproduce](#reproduce-the-bench-experiments)

## Research question

Could a wearable system identify a visually distracting object and adapt the visual information presented to its wearer, without requiring every part of a real scene to be processed or altered?

The early attention-support design grew out of shared AlineX user research. This repository traces the technical experiments of **ADHD Glasses** and the later GAZE form iteration rather than treating the AlineX system or CAP team workstation as the author’s eyewear design. The attention-support bench tests are not validation of GAZE’s mobile-office workflow or final optical system. Failed experiments are retained alongside successful ones so design decisions remain traceable.

## Prototype in action

| Physical prototyping | Component mounting |
| :---: | :---: |
| ![Cardboard spectacle-profile mock-up beside the original frame](assets/cardboard-iteration.jpg) | ![Close-up of a camera module fixed to the prototype glasses](assets/prototype-mount.jpg) |
| Cardboard and cut-out exploration | Off-head camera fixation and wiring |

![ESP32-CAM connected to a small OLED displaying the class label phone](assets/oled-object-label.jpg)
*Early ESP32-CAM/OLED bench test: the display received an object class label. This is a classification demonstration, not spatially localized object detection.*

![Short silent excerpt showing the real wired hardware on the workbench](assets/bench-hardware.gif)
*Original workbench footage, cropped to show only the apparatus; this demonstrates hardware handling and does not establish detection or gaze accuracy. [Download silent clip (MP4)](assets/bench-hardware.mp4).*

The later PC-based bench prototype separates the inward-facing eye camera, the outward-facing scene camera and the display output. The key research work is the distinction between actual measured eye-detection results, coordinate calibration and the uncompleted optical alignment stage.

## Form evolution: from attention support to GAZE

The same eyewear exploration progressed from a camera/display concept and hand-built test rig to two generations of detailed CAD. The later GAZE form was developed as the glasses component of the collaborative CAP product-system course; the author's contribution here is eyewear form, component packaging, CAD, CMF and interaction concept. The separate workstation/backpack was a teammate's contribution.

| Early attention-support concept | GAZE generation 1 | GAZE generation 2 |
| :---: | :---: | :---: |
| ![October concept render on a mannequin](assets/concept-render.jpg) | ![First-generation black translucent CAD render](assets/gaze-form-gen1.jpg) | ![Second-generation transparent CAD render](assets/gaze-form-gen2.jpg) |
| Early camera/display placement | Initial component envelopes and assembly layout | Refined component-fit geometry and daily-wear silhouette |

### What changed in the two GAZE CAD generations?

| CAD parameter | Generation 1 | Generation 2 | Design change |
| --- | ---: | ---: | --- |
| Temple height | 19.6 mm | 9.6 mm | 51% reduction |
| Temple thickness | 6.0 mm | 5.2 mm | 13% reduction |
| Front-frame band width | 6.5 mm | 4.0 mm | 38% reduction |
| Estimated whole-device mass | ~40 g | ~32 g | ~20% lower (design estimate) |

These values are documented CAD dimensions and estimated mass from the December V15 course boards, **not** measurements of a fabricated, worn product. The iteration moved from maximum component envelopes to a shell shaped around component sizes, with front-mounted optics/cameras, distributed temple batteries/control electronics, a detachable wider nose support and curved ear-hook retention. The design avoids broad forehead contact as an everyday-wear consideration; comfort, real mass, optical performance and ergonomics have not been validated on users.

![Second-generation exploded assembly showing front-frame, temple and electronic component layers](assets/gaze-exploded.jpg)

| Component packaging / front frame | Temple PCB and electrical-routing study |
| :---: | :---: |
| ![Rendered front camera and sensor detail](assets/gaze-front-sensor.jpg) | ![Rendered temple PCB, batteries and traces](assets/gaze-temple-detail.jpg) |

The GAZE interaction **concept** uses gaze preselection, deliberate blink confirmation and brief near-eye notifications, with detailed work continuing at a workstation. It applies the earlier investigation of gaze/display to another task context; the course render, CAD and storyboard are not end-to-end bench validation. The 42-component CAD rebuild and four-view projection checks were documented separately; these checks do not replace 3D interference, optical alignment or wearable testing.


## How the current bench system works

![Bench data flow: eye camera and scene camera through PC processing, mask decision, HTTP command and OLED output](assets/bench-system-flow.png)

- The historical Phase 1 implementation uses a fixed simulated distractor rectangle in place of YOLO. The gaze and OLED response were real.
- The later PC-side Phase 2 variant uses real YOLOv8 object detections. It does **not** perform on-device FOMO detection or prove reliable wearable operation.
- Scene-to-OLED geometric mapping is a linear scaling placeholder. Optical alignment, safety, usability and clinical effectiveness remain unvalidated.

## What the experiments show

![Aggregate summary of manually reviewed pupil detection and mount displacement results](assets/experiment-results.svg)

These are small, condition-specific bench observations, not a generalizable model-accuracy benchmark:

| Route or test condition | Manually reviewed outcome |
| --- | --- |
| OV9281 + Otsu, no active IR | 0/20 (0%) |
| OV9281 + Otsu, 850 nm IR | 22/81 (27.2%, eligible frames) |
| OV9281 + EllSeg, no active IR | 13/15 (86.7%, eligible static frames); 13/20 all frames |
| OV9281 + EllSeg, no active IR, sampled video re-test | 12/14 (85.7%, sampled frames) |
| GC0308 + EllSeg, no active IR | 53/61 (86.9%, eligible static frames); 53/62 all samples |
| GC0308 after fixed mounting, short continuous-video re-test | 24/26 all frames; 24/24 after excluding two blink frames |

One before/after mount comparison reduced median image displacement from **10.3 px to 2.3 px (~78%)**; this is a frame-displacement statistic, not gaze error or accuracy. The small 24/24 result does not prove perfect detection.

Methodological decisions:

1. Compare algorithm outputs with manual review; do not treat a passing score as a correct pupil fit.
2. Keep all-frame denominators and eligibility exclusions visible where documented.
3. Separate detector feasibility from real-time throughput, gaze-coordinate calibration, optical mapping and system usability.
4. Retain failed tests. Classical thresholding failed without IR, starburst was insufficient, MediaPipe required full-face input, and the compact GC0308 only became viable in this setup after switching to EllSeg.
5. Prefer the simpler PC-tethered feasibility route over a Raspberry Pi standalone design until the sensing and interaction assumptions are verified.

For the complete methods, recorded results and corrections, see [the experiment report](261004/experiment_report.md), particularly sections 7f–7k. Phase 1's first real gaze-to-OLED run and Phase 2's initial real YOLO experiment are documented in sections 7j and 7k. The latter established a functioning chain in a bench trial, but detection instability remained a significant limitation.

## Technical trail

| Milestone | What changed | Evidence |
| --- | --- | --- |
| 2026-09 | Edge AI baseline; a closed-set classifier exposed the limits of training object labels | [Concept mindmap](260912/vision-experiment-mindmap.md), [early ESP32-CAM firmware](260919/) |
| 2026-10-03 | Object-label output confirmed on the OLED | [ESP32-CAM + OLED firmware](261003/) |
| 2026-10-04 onward | OV9281 and GC0308 compared; Otsu, starburst, MediaPipe and EllSeg explored | [Experimental report](261004/experiment_report.md) |
| 2026-10-10 to 10-16 | Abandoned Raspberry Pi all-in-one route in favor of PC-direct control | [Historical route](261010/dual-camera-glasses-roadmap.md), [PC feasibility](261014/pc-direct-control-feasibility.md), [hardware plan](261016/mounting-and-power-plan.md) |
| 2026-10-21 | Industrial-design concept render | [Original render directory](261021/) |
| 2026-10-22 | Scene streaming with an HTTP mask command; simulated input proof of concept | [Integration notes and firmware](261022/README.md) |
| 2026-10-29 to 10-30 | GC0308 + EllSeg re-tests; fixed camera mounting | [Camera and inference scripts](261029/) |
| 2026-10-30 to 11-04 | Real gaze-to-OLED command path; later initial PC-side YOLO test | [Phase 1 notes](261030/README.md), [Phase 2 variant](261030/phase2_fusion_pc_yolo.py), [report sections 7j–7k](261004/experiment_report.md) |
| 2026-11-06 | Module A wired PCB plan and wireless upgrade direction | [PCB plan](261106/module-a-pcb-design.md), [fit and CAD follow-up](docs/module-a-design-update.md) — design only, fabrication unverified |
| 2026-12 | GAZE form iteration in the CAP team course, two CAD generations and component packaging | [Form evolution](#form-evolution-from-attention-support-to-gaze) and [exploded CAD rendering](assets/gaze-exploded.jpg); form study only |

Other experimental plans: [multisensory empathy-task design](260907/experiment-design-empathy-tool.md) and [auditory-stimulus study protocol](260924/auditory-stimulus-experiment-plan.md). These are research designs, not completed participant studies.

## Reproduce the bench experiments

This is a hardware-specific research repository, not an install-and-run application. Select the appropriate experiment folder and read its notes before running. The experiments used Windows, Python, OpenCV, NumPy, PyTorch, Arduino IDE and ESP32 firmware. EllSeg's upstream implementation and pretrained weights, plus Ultralytics YOLOv8 weights, are not bundled. See [the experiment report](261004/experiment_report.md) section 7f.1 for EllSeg setup. Consult upstream licenses before using third-party assets.

1. Flash the applicable ESP32-CAM/OLED firmware using Arduino IDE and its ESP32 board package; read the [hardware notes](261022/README.md) for the relevant configuration.
2. Identify the GC0308 camera and perform a fresh calibration on your own hardware (recalibrate after remounting):
   ```bash
   python "261004/gc0308/identify_gc0308.py"
   python "261030/calibration_gc0308_oled.py" --camera-index <camera-index>
   ```
3. For Phase 1, use the [phase1_fusion.py](261030/phase1_fusion.py) workflow:
   ```bash
   python "261030/phase1_fusion.py" --esp32-ip <your-device-ip>
   ```
4. For the later PC-side detection variant, obtain the compatible `yolov8n.pt` weight from its official source and place it under `261030/`; install the applicable Ultralytics package.
   ```bash
   python "261030/phase2_fusion_pc_yolo.py" --esp32-ip <your-device-ip> --target-class "cell phone"
   ```

Use a private local network and non-identifying demonstration objects. Do not assume the recorded calibration or detection confidence carries over to another camera, user or mount. The original dated directories remain in place so cross-references and scripts retain their project context.

## Current scope & limitations

**Observed:** the initial bench object-label/OLED test, sampled pupil-detection experiments, mounted-camera comparison, real pupil-coordinate-to-OLED command path and an initial PC-side YOLO fusion run. **Designed and documented separately:** the later GAZE two-generation CAD/form evolution, packaging and exploded rendering.

**Still experimental:** generalized gaze precision, stable real-world scene detection, scene-to-display optical registration, OLED projection/occlusion performance, compact wearable integration, usability, and any clinical or functional benefit.

This README deliberately shows only non-identifying hardware imagery and aggregate data. Do not publish or redistribute eye/face recordings or other participant-level material without appropriate permissions. The media demonstrates the design and apparatus, not a completed medical product.

## License and acknowledgments

The repository's [MIT license](LICENSE) applies as stated to its licensed project files. Third-party tools and models (EllSeg, MediaPipe, Ultralytics YOLOv8, ESP32 libraries and related dependencies) retain their own licenses. Their weights and external source code are not supplied as part of this README.

