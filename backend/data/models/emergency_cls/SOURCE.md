# Source of these weights

`probe.npz` and `operating_point.json` are copied, unmodified, from
https://github.com/Sachin196267/traffic-violation-system (the "TraffiSense"
project), path `runs/ambulance_cls/`.

They are **not** trained by this project. No ambulance/emergency-vehicle
dataset was available on this machine (see CLAUDE.md 4.2 - Phase T4 was
blocked for that reason), so this classifier was adopted from that public
repository instead of being trained from scratch. Say this plainly in the
project report - do not present it as an in-house trained model.

What it is: a logistic-regression head (`coef`, `intercept`, `classes` -
just three small numpy arrays, no sklearn object) on top of CLIP ViT-B/16
(`open_clip`, pretrained tag `datacomp_xl_s13b_b90k`) image embeddings of a
cropped vehicle. Classes: ambulance / police / fire / other.

Reported accuracy (from the source repo's `MODELS.md`, held-out video
tracks, 5-fold leave-cameras-out): 0 of 2450 ordinary vehicles wrongly
exempted; 84% of real emergency vehicles exempted or flagged for review.
Operating thresholds (in `operating_point.json`): t_exempt=0.956,
t_review=0.541, applied to the summed probability of the ambulance+police+
fire classes.

The source repository has no top-level LICENSE file; MODELS.md states
licence restrictions for its signal-state and triple-rider weights only; it
does not flag this classifier. Treated here as adapted third-party
open-source code/weights for academic, non-commercial coursework use -
credit the original author in any report or submission.

See `backend/detection/emergency_classifier.py` for the integration code.
