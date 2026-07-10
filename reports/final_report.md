# FER2013 / FER+ Final Report

## Final Model

- Model: `resnet18_ferplus_majority`
- Label mode: `ferplus_majority`
- Checkpoint: `reports\checkpoints\phase9_ferplus_majority_best.pt`
- Classes: `neutral, happiness, surprise, sadness, anger, disgust, fear, contempt`

## PrivateTest Policy

`PrivateTest` was used only in Phase 11 after model selection. These metrics must not be used for further hyperparameter tuning.

## Final Metrics

   loss  accuracy  balanced_accuracy  macro_f1  weighted_f1
0.86802  0.812183           0.631003  0.670132     0.807695

## Per-Class Metrics

       class  precision   recall  f1-score     support
     neutral   0.807721 0.862124  0.834036 1262.000000
   happiness   0.895016 0.909483  0.902191  928.000000
    surprise   0.832230 0.849099  0.840580  444.000000
     sadness   0.660050 0.599099  0.628099  444.000000
       anger   0.777429 0.763077  0.770186  325.000000
     disgust   0.692308 0.391304  0.500000   23.000000
        fear   0.711864 0.451613  0.552632   93.000000
    contempt   0.666667 0.222222  0.333333   27.000000
    accuracy   0.812183 0.812183  0.812183    0.812183
   macro avg   0.755411 0.631003  0.670132 3546.000000
weighted avg   0.808032 0.812183  0.807695 3546.000000

## Confusion Matrix

    true_label  pred_neutral  pred_happiness  pred_surprise  pred_sadness  pred_anger  pred_disgust  pred_fear  pred_contempt
  true_neutral          1088              44             20            86          19             1          2              2
true_happiness            40             844             14            12          15             0          3              0
 true_surprise            31              11            377             8          11             0          6              0
  true_sadness           131              25              4           266          12             1          4              1
    true_anger            35              15              9            14         248             2          2              0
  true_disgust             3               3              2             3           3             9          0              0
     true_fear             7               1             26            10           7             0         42              0
 true_contempt            12               0              1             4           4             0          0              6

## Artifacts

- Metrics: `reports\metrics\final_test_metrics.json`
- Predictions: `reports\metrics\final_test_predictions.csv`
- Confusion matrix figure: `reports\figures\final_test_confusion_matrix.png`