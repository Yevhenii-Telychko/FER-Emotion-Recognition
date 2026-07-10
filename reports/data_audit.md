# FER2013 / FER+ Data Audit Report

Phase 1 status: **PASS**

## Detected files

- FER2013 CSV: `..\data\ferplus\fer2013.csv`
- FER+ CSV: `..\data\ferplus\fer2013new.csv`

## Shapes

- FER2013 shape: `(35887, 3)`
- FER+ shape: `(35887, 12)`

## Basic checks

                        check_name status                                                                                                                                            details
               same_number_of_rows   PASS                                                                                                                FER2013 rows=35887, FER+ rows=35887
          usage_matches_row_by_row   PASS                                                                                                             Usage columns are identical row-by-row
     fer_usage_values_are_expected   PASS                                                                                            Found values: ['PrivateTest', 'PublicTest', 'Training']
 ferplus_usage_values_are_expected   PASS                                                                                            Found values: ['PrivateTest', 'PublicTest', 'Training']
         emotion_values_are_0_to_6   PASS                                          Found values: [np.int64(0), np.int64(1), np.int64(2), np.int64(3), np.int64(4), np.int64(5), np.int64(6)]
    no_missing_critical_fer_values   PASS                                                                                                            {'emotion': 0, 'pixels': 0, 'Usage': 0}
no_missing_critical_ferplus_values   PASS {'Usage': 0, 'neutral': 0, 'happiness': 0, 'surprise': 0, 'sadness': 0, 'anger': 0, 'disgust': 0, 'fear': 0, 'contempt': 0, 'unknown': 0, 'NF': 0}

## Pixel validation summary

 total_rows  invalid_length_rows  invalid_numeric_rows  global_min_pixel  global_max_pixel  rows_below_0  rows_above_255
      35887                    0                     0                 0               255             0               0

## Usage distribution

      Usage  count    share
   Training  28709 0.799983
 PublicTest   3589 0.100008
PrivateTest   3589 0.100008

## Emotion distribution

 emotion_id  count emotion_name    share
          0   4953        angry 0.138017
          1    547      disgust 0.015242
          2   5121         fear 0.142698
          3   8989        happy 0.250481
          4   6077          sad 0.169337
          5   4002     surprise 0.111517
          6   6198      neutral 0.172709

## FER+ majority distribution

majority_label  count    share
       neutral  12906 0.359629
     happiness   9355 0.260679
      surprise   4462 0.124335
       sadness   4371 0.121799
         anger   3111 0.086689
          fear    819 0.022822
       disgust    248 0.006911
       unknown    222 0.006186
      contempt    216 0.006019
            NF    177 0.004932

## FER+ vote summary

 negative_vote_count  min_vote_sum  max_vote_sum  mean_vote_sum  majority_unknown_count  majority_nf_count  missing_image_name_count  empty_image_name_count
                   0             9            10       9.999972                     222                177                       173                     173

## Duplicate and leakage summary

 duplicate_pixel_rows_total  training_publictest_overlap  training_privatetest_overlap  publictest_privatetest_overlap
                       1853                          270                           278                              43

## Critical failures

No critical failures.

## Warnings

- Empty Image name rows: 173
- Majority unknown rows: 222
- Majority NF rows: 177
- Duplicate pixel rows: 1853
- Potential leakage training_publictest_overlap: 270
- Potential leakage training_privatetest_overlap: 278
- Potential leakage publictest_privatetest_overlap: 43
