## Purpose

To identify the range of unique values, whether categorical or numerically discrete or continuous. This overview will also reveal the features that are missing values, allowing us to calculate what proportion of the total values are missing and therefore helping us decide on how to clean up these gaps. 

Note: `unknown` is a value included in the csv file, whereas `none` refers to actually missing values.

The total number of data points (images) is 10,015. For readability, occurrence tables will be separated by feature. 

### Diagnosis (```dx```)

| Value | Count  |   % of Total  |
| ------ | ------ |    ------ |  
|  akiec |   327     |  3.27     | 
|  bcc   |    514    | 5.13    | 
|  mel   |   1113     | 11.11     | 
|  bkl   |   1099     | 10.97     | 
|  df    |  115      | 1.15     | 
|  nv    |   6705     | 66.95     | 
|  vasc  |    142    | 1.42     | 

Of these values, the first 3 categories are considered malignant conditions, and the latter 4 are benign. Therefore, we can also view the data in terms of this binary:

| Category | Total Count  | % of Total  |
| ------ | ------ | ------ |    
|  Malignant |   1954     | 19.51 |
|  Benign |   8061     | 80.49 |

### ```sex```

| Value | Count  |   % of Total  |
| ------ | ------ |    ------ |
|  male |   5406     |  53.98 |
|  female   |    4552    | 45.45 |
|  unknown   |   57     | 0.57 |

### ```age```

| Value | Count  |   % of Total  |
| ------ | ------ |    ------ |
|  0 |   39     |  0.39 |
|  5 |    86    | 0.86 |
|  10 |   41     | 0.4 |
|  15 |   77     | 0.77 |
|  20 |   169     | 1.69 |
|  25 |   247     | 2.47 |
|  30 |   464     | 4.63 |
|  35 |   753     | 7.51 |
|  40 |   985     | 9.84 |
|  45 |   1299     | 12.97 |
|  50 |   1187    | 18.84 |
|  55 |   1009     | 10.07 |
|  60 |   803     | 8.01 |
|  65 |   731     | 7.23 |
|  70 |   756     | 7.55|
|  75 |   618     | 6.17 |
|  80 |   404     | 4.03 |
|  85 |   290     | 2.9 |
| none | 57 | 0.57|

### ```localization```

| Value | Count  |   % of Total  |
| ------ | ------ |    ------ |
|  abdomen |   1022     |  10.2 |
|  acral |    7    | 0.07 |
|  back |   2192     | 21.89 |
|  chest |   407     | 4.06 |
|  ear |   56     | 0.56 |
|  face |   754     | 7.53 |
|  foot |   319     |  3.19 |
|  genital |    48    | 0.48 |
|  hand |   90     | 0.9 |
|  lower extremity |   2077     | 20.7 |
|  neck |   168     | 1.68 |
|  scalp |   128     | 1.28 |
|  trunk |   1404     | 14.01 |
|  upper extremity |   1118     | 11.16 |
|  unknown |   234     | 2.34 |

### Features Omitted:

```dx_type```: This feature is omitted because its values describe the method with which the dermatological diagnosis was confirmed (e.g. via histopathology or clinical diagnosis), which is not relevant to our system's predictive capacity; users of our system will in almost all cases not have access to these formal diagnostic methods and will therefore be submitting photographs that were taken by an ordinary digital camera.