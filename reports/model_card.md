# Model Card: FER2013 / FER+ Facial Expression Recognition

## Model

- Architecture: `resnet18_ferplus_majority`
- Backbone: `ResNet18`
- Input: grayscale FER image resized to `224x224`, repeated to 3 channels
- Output classes: `neutral, happiness, surprise, sadness, anger, disgust, fear, contempt`

## Dataset

The project uses FER2013 images decoded from the `pixels` column and FER+ annotation votes. The final model uses FER+ majority labels and excludes technical categories `unknown` and `NF` from target classes.

## Metrics

   loss  accuracy  balanced_accuracy  macro_f1  weighted_f1
0.86802  0.812183           0.631003  0.670132     0.807695

## Intended Use

This model is intended for educational analysis of facial expression recognition on FER2013 / FER+ style benchmark data.

## Limitations

- FER2013 images are low-resolution `48x48` grayscale faces.
- Labels describe visible facial expressions, not true internal emotions.
- Performance may not transfer to real-world images, video, different cameras, lighting, age groups, cultures, or occlusions.
- Rare classes such as `contempt`, `disgust`, and `fear` may have less stable metrics due to lower support.

## Bias Risks

Facial expression datasets may contain demographic imbalance and annotation bias. Model errors may be uneven across demographic groups that are not explicitly measured in FER2013 / FER+.

## Known Failure Modes

- Confusion between visually similar expressions such as sadness, neutral, fear, and anger.
- Sensitivity to low contrast, saturation, occlusion, pose, and image artifacts.
- Overconfident predictions on ambiguous facial expressions.

## Where Not To Use

Do not use this model for high-stakes decisions, mental health assessment, surveillance, hiring, law enforcement, identity inference, or claims about a person's true emotional state.

## External Holdout Recommendation

Before any deployment-like use, evaluate on an external holdout dataset collected from the target domain, with demographic and acquisition-condition slices reported separately.

## PrivateTest Policy

`PrivateTest` was used once in Phase 11 after model selection. Further tuning on this result would invalidate it as a final test estimate.