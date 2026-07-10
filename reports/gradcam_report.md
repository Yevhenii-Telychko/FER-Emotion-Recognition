# Grad-CAM Explainability Report

Model: `resnet18_ferplus_majority`
Checkpoint: `reports\checkpoints\phase9_ferplus_majority_best.pt`
Validation accuracy on selected split: `0.8292`
Generated Grad-CAM figures: `39`

## Example Groups

- `correct_high_confidence`: 8 examples
- `wrong_high_confidence`: 5 examples
- `low_confidence`: 8 examples
- `frequent_confusion_pairs`: 9 examples
- `minority_classes`: 9 examples

## Frequent Confusion Pairs

true_label pred_label  count
   sadness    neutral     98
   neutral    sadness     85
   neutral  happiness     52

## Minority Labels

- contempt
- disgust
- fear

## Interpretation Checklist

Good evidence: Grad-CAM focuses on eyes, eyebrows, mouth and facial expression features.
Bad evidence: Grad-CAM focuses on background, image borders, hair, clothes or artifacts.

## Saved Examples

                   group  row_id true_label pred_label  confidence  is_correct                                                                            gradcam_path
 correct_high_confidence   32274  happiness  happiness    1.000000        True reports\gradcam\correct_high_confidence\01_row0032274_true-happiness_pred-happiness.png
 correct_high_confidence   31873      anger      anger    1.000000        True         reports\gradcam\correct_high_confidence\02_row0031873_true-anger_pred-anger.png
 correct_high_confidence   28941   surprise   surprise    1.000000        True   reports\gradcam\correct_high_confidence\03_row0028941_true-surprise_pred-surprise.png
 correct_high_confidence   30946      anger      anger    1.000000        True         reports\gradcam\correct_high_confidence\04_row0030946_true-anger_pred-anger.png
 correct_high_confidence   30913    sadness    sadness    1.000000        True     reports\gradcam\correct_high_confidence\05_row0030913_true-sadness_pred-sadness.png
 correct_high_confidence   29328    neutral    neutral    1.000000        True     reports\gradcam\correct_high_confidence\06_row0029328_true-neutral_pred-neutral.png
 correct_high_confidence   31118  happiness  happiness    1.000000        True reports\gradcam\correct_high_confidence\07_row0031118_true-happiness_pred-happiness.png
 correct_high_confidence   30876   surprise   surprise    1.000000        True   reports\gradcam\correct_high_confidence\08_row0030876_true-surprise_pred-surprise.png
   wrong_high_confidence   29761      anger    sadness    1.000000       False         reports\gradcam\wrong_high_confidence\01_row0029761_true-anger_pred-sadness.png
   wrong_high_confidence   31823   contempt    neutral    0.999998       False      reports\gradcam\wrong_high_confidence\02_row0031823_true-contempt_pred-neutral.png
   wrong_high_confidence   31367    sadness    neutral    0.999993       False       reports\gradcam\wrong_high_confidence\03_row0031367_true-sadness_pred-neutral.png
   wrong_high_confidence   31555    sadness    neutral    0.999990       False       reports\gradcam\wrong_high_confidence\04_row0031555_true-sadness_pred-neutral.png
   wrong_high_confidence   32273  happiness    neutral    0.999986       False     reports\gradcam\wrong_high_confidence\05_row0032273_true-happiness_pred-neutral.png
          low_confidence   29135    neutral      anger    0.309467       False                reports\gradcam\low_confidence\01_row0029135_true-neutral_pred-anger.png
          low_confidence   28733    sadness  happiness    0.310593       False            reports\gradcam\low_confidence\02_row0028733_true-sadness_pred-happiness.png
          low_confidence   30612   surprise    sadness    0.316025       False             reports\gradcam\low_confidence\03_row0030612_true-surprise_pred-sadness.png
          low_confidence   31893    neutral      anger    0.316946       False                reports\gradcam\low_confidence\04_row0031893_true-neutral_pred-anger.png
          low_confidence   32088    sadness    disgust    0.330897       False              reports\gradcam\low_confidence\05_row0032088_true-sadness_pred-disgust.png
          low_confidence   31672    sadness    neutral    0.342399       False              reports\gradcam\low_confidence\06_row0031672_true-sadness_pred-neutral.png
          low_confidence   29651    neutral   surprise    0.345402       False             reports\gradcam\low_confidence\07_row0029651_true-neutral_pred-surprise.png
          low_confidence   29202       fear       fear    0.357474        True                    reports\gradcam\low_confidence\08_row0029202_true-fear_pred-fear.png
frequent_confusion_pairs   31367    sadness    neutral    0.999993       False    reports\gradcam\frequent_confusion_pairs\01_row0031367_true-sadness_pred-neutral.png
frequent_confusion_pairs   31555    sadness    neutral    0.999990       False    reports\gradcam\frequent_confusion_pairs\02_row0031555_true-sadness_pred-neutral.png
frequent_confusion_pairs   31701    sadness    neutral    0.999979       False    reports\gradcam\frequent_confusion_pairs\03_row0031701_true-sadness_pred-neutral.png
frequent_confusion_pairs   32111    neutral    sadness    0.999957       False    reports\gradcam\frequent_confusion_pairs\04_row0032111_true-neutral_pred-sadness.png
frequent_confusion_pairs   28985    neutral    sadness    0.999949       False    reports\gradcam\frequent_confusion_pairs\05_row0028985_true-neutral_pred-sadness.png
frequent_confusion_pairs   30756    neutral    sadness    0.999928       False    reports\gradcam\frequent_confusion_pairs\06_row0030756_true-neutral_pred-sadness.png
frequent_confusion_pairs   30510    neutral  happiness    0.999941       False  reports\gradcam\frequent_confusion_pairs\07_row0030510_true-neutral_pred-happiness.png
frequent_confusion_pairs   29031    neutral  happiness    0.999915       False  reports\gradcam\frequent_confusion_pairs\08_row0029031_true-neutral_pred-happiness.png
frequent_confusion_pairs   30984    neutral  happiness    0.999892       False  reports\gradcam\frequent_confusion_pairs\09_row0030984_true-neutral_pred-happiness.png
        minority_classes   29732   contempt   contempt    0.999012        True          reports\gradcam\minority_classes\01_row0029732_true-contempt_pred-contempt.png
        minority_classes   32213   contempt   contempt    0.998881        True          reports\gradcam\minority_classes\02_row0032213_true-contempt_pred-contempt.png
        minority_classes   29221   contempt   contempt    0.997888        True          reports\gradcam\minority_classes\03_row0029221_true-contempt_pred-contempt.png
        minority_classes   30550    disgust    disgust    0.999919        True            reports\gradcam\minority_classes\04_row0030550_true-disgust_pred-disgust.png
        minority_classes   32260    disgust    disgust    0.999919        True            reports\gradcam\minority_classes\05_row0032260_true-disgust_pred-disgust.png
        minority_classes   31368    disgust    disgust    0.999711        True            reports\gradcam\minority_classes\06_row0031368_true-disgust_pred-disgust.png
        minority_classes   30723       fear       fear    0.999999        True                  reports\gradcam\minority_classes\07_row0030723_true-fear_pred-fear.png
        minority_classes   28765       fear       fear    0.999999        True                  reports\gradcam\minority_classes\08_row0028765_true-fear_pred-fear.png
        minority_classes   31188       fear       fear    0.999997        True                  reports\gradcam\minority_classes\09_row0031188_true-fear_pred-fear.png