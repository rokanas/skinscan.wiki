## Purpose

To demonstrate the relationships between the metadata features, allowing us to understand how closely related they are and helping us make decisions later at the feature engineering stage.

If two features have a **highly positive correlation** (approaching 1), this signifies a direct relationship (as one feature increases in value, the other tends to increase as well), and vice versa for **negative correlations** (approaching -1, where one feature increase leads to the other decreasing). A correlation near 0 implies no linear relationship between the features.

Thus, if we find that two features are highly correlated (e.g. \> 0.9), we can consider one of them to be redundant and remove it to simplify the model. Conversely, if some features have a strong relationship with the target (`dx_binary`), we can assume they are more important to our model's predictive capacity.

## Drawbacks and Considerations

- This view only shows linear relationships between features and the target (`dx_binary`). It doesn't really capture more complex linear patterns that are likely to exist, which is usually the case in medical data.
- This preliminary analysis only pertains to the meta-features and does not yet consider them in conjunction with the image files, which is crucial for an accurate view. Therefore, this is meant only as a starting point.

## Correlation Matrix

### Data Pre-processing

- For a simpler visualization, the [7 different values for `dx`](Column-Value-Occurrence) have been generalized to `dx_binary`, where 0 represents _benign_ and 1 represents _malignant_.
- One-hot encoding has been preformed on categorical values with no intrinsic order (in this case, `sex` and `localization`).
- `age` remains intact as a feature as it has an intrinsic order, as its magnitude / ordering has a meaning; age 85 being older than age 10 can affect its relevance in predictions.
- As in the [value occurrence assessment](Column-Value-Occurrence), `dx_type` is omitted because its values describe the method with which the dermatological diagnosis was confirmed (e.g. via histopathology or clinical diagnosis), which is not relevant to our system's predictive capacity; users of our system will in almost all cases not have access to these formal diagnostic methods and will therefore be submitting photographs that were taken by an ordinary digital camera.

![newplot__5_](https://github.com/user-attachments/assets/42c95f42-46bd-4c3d-9296-efec27d961b7)

### Observations

- We can see a relatively stronger positive relationship between `dx_binary` and the following: `age`, `localization_face` and `localization_trunk`.
- In addition, localization values that represent parts of the body that are more exposed to the sun generally have positive relationships to `dx_binary`, while others that are typically covered (e.g. `localization_genital`) have negative relationships, which makes intuitive sense.
  * Both of the above observations fall in line with medical research ([source](https://www.cancer.org/cancer/types/melanoma-skin-cancer/causes-risks-prevention/risk-factors.html))
- Correlations between the rest of the features are generally weak.
  * This emphasizes the importance of the two points raised above: linear relationships aren't sufficient for observing patterns within this data, and it must also be analysed in conjunction with processed image data.
- Different categories of one-hot encoded features (`sex` and `localization`) intuitively should reflect inverse relationships, as they are mutually exclusive (e.g. if `localization_face` is true, then all others must be false). However, this is not reflected in the matrix, which in some instances even shows a mildly positive relationship (e.g. `localization_back` and `localization_lower_extremity`). We presume this is due to data imbalance, as some values appear much more frequently while others are rare, creating apparent linear relationships due to the way the data is distributed.

## Conclusions

In conclusion, the visualization has helped determine the following: 
- Age and certain localization values are likely stronger predictive features and can be considered more prominently for our initial feature set.
- One of the strongest predictive feature is likely to be the image itself.
- At face value, there is no use in discarding any other category from the final model as other independent features don't correlate with each other strongly enough to be rendered redundant.