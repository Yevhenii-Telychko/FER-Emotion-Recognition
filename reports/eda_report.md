# FER2013 / FER+ EDA Report

Rows: `35887`

## Cleaning policy

Default clean manifests exclude only objectively broken images and FER+ `unknown` / `NF` labels.
FER2013 vs FER+ disagreement rows are kept for main training and treated as label-noise signal.

 total_rows  clean_rows  excluded_rows  bad_image_quality_rows  unknown_or_nf_rows  disagreement_rows_kept  high_confidence_ferplus_rows
      35887       35488            399                      14                 399                   13128                         23320

## FER2013 class distribution

emotion_name  count    share
       happy   8989 0.250481
     neutral   6198 0.172709
         sad   6077 0.169337
        fear   5121 0.142698
       angry   4953 0.138017
    surprise   4002 0.111517
     disgust    547 0.015242

## Class by split

emotion_name  test  train  valid
       angry   491   3995    467
     disgust    55    436     56
        fear   528   4097    496
       happy   879   7215    895
     neutral   626   4965    607
         sad   594   4830    653
    surprise   416   3171    415

## FER+ majority distribution

ferplus_major_label  count    share
            neutral  12906 0.359629
          happiness   9355 0.260679
           surprise   4462 0.124335
            sadness   4371 0.121799
              anger   3111 0.086689
            disgust    248 0.006911
               fear    819 0.022822
           contempt    216 0.006019
            unknown    222 0.006186
                 NF    177 0.004932

## Unknown / NF summary

split ferplus_major_label  count
 test                  NF     16
 test             unknown     27
train                  NF    150
train             unknown    170
valid                  NF     11
valid             unknown     25

## Brightness summary

  count       mean       std  min        25%        50%        75%        max
35887.0 129.385857 33.522131  0.0 106.781681 129.544266 152.629333 248.087234

## Contrast summary

  count      mean       std  min       25%       50%       75%        max
35887.0 54.056967 13.662974  0.0 44.506907 53.635132 63.148335 114.151985

## FER vs FER+ disagreement

Disagreement rows excluding unknown/NF: `13128`
Disagreement rows kept in clean manifests: `13128`

## FER+ entropy summary

  count     mean      std  min  25%      50%      75%  max
35887.0 0.763992 0.605165 -0.0 -0.0 0.764205 1.224394 2.75
