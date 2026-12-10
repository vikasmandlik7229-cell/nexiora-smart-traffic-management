# Source of these weights

`best.pt` is copied, unmodified, from
https://github.com/Sachin196267/traffic-violation-system (the "TraffiSense"
project), path `models/license_plate_best.pt`.

Not trained by this project - same reasoning as
`data/models/emergency_cls/SOURCE.md`: no number-plate dataset of our own
was available, so this reuses the published TraffiSense detector instead of
training a new one from scratch. Say this plainly in the project report.

What it is: a YOLO detection model, single class `license_plate`. Reported
accuracy (source repo's `MODELS.md`): 99.4% plate recall on Indian vehicle
plates.

Scope note: this project only uses it for DETECTION (finding and cropping
the plate region for violation evidence), not OCR/reading the plate's
characters. The source repo's OCR step (`plates/ocr/indian_reader_v2.onnx`)
needs a separate Python environment (fast-plate-ocr + onnxruntime) and
multi-frame voting across a whole video clip, which was judged a
materially bigger feature than "show a close-up plate photo alongside the
violation" - a natural follow-up if character-level reading is wanted
later. See `backend/detection/plate_detector.py` for the integration code.

No top-level LICENSE file exists in the source repository (see
`data/models/emergency_cls/SOURCE.md`'s note on this) - treated here as
adapted third-party open-source code/weights for academic, non-commercial
coursework use.
