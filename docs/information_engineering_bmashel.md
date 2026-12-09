# Information Engineering – Masha Bohomolova (bmashel)

Sections for the Data Assessment (document 2), part **Information Engineering**:

1. Data Association – Entity Relationship Diagram (Figure 8)
2. Data Availability & Causal Factors (Table "Data Availability")
3. Quantification of Success

Numbers below come from the dataset in `data/` (8 CSV files, `middelburg - 001` … `008`) and can be reproduced with the last section of `projecct.ipynb`.

---

## 1. Data Association – Entity Relationship Diagram

![ERD Cool Neighbourhoods](erd.svg)

*Figure 8. Entity Relationship Diagram / causal model for Cool Neighbourhoods.*

**How to read the ERD.** Blue boxes are real-world business entities, purple boxes are actions (processing steps). Attributes with a green ✓ are present in the dataset; grey ✗ attributes are causal factors that are not.

- **Regional weather** (KNMI) heats or cools each **location** and drives the temperature and pressure the sensors record.
- A **location / street** (tree or lantern) or a **home** (indoor) *hosts* a **sensor**. The relation between location and sensor is two-way: the sensor only describes the location where it hangs.
- **Residents** live in the homes. Their behaviour (opening windows, fans, cooking) affects indoor temperature, and they give consent for indoor sensors.
- Every ~30 minutes the sensor *records* a **measurement** (timestamp, temperature, humidity, pressure, battery voltage).
- Measurements go through rule-based **quality control** and are turned into a **heat-stress index** (the target). An **ML model** (clustering plus a Random Forest / XGBoost classifier) learns this target and produces a **prediction / heat map**.
- The **municipality & GGD** use the prediction to *decide*, so a human stays in the loop (augmentation). They co-create the plans with **residents**, which is a two-way relation.
- The resulting **intervention** (greening, shading, warnings) *changes the location*. This feedback loop (dashed arrow) is how the project can measure afterwards whether a measure worked.

---

## 2. Data Availability & Causal Factors

| # | Business Entity | Causal Factor | Yes | No |
|---|---|---|:-:|:-:|
| 1 | Measurement (microclimate) | Air temperature (`Temperature1`) | X | |
| 2 | | Relative humidity (`Humidity1`) | X | |
| 3 | | Air pressure (`Pressure1`) | X | |
| 4 | | Time of day / season / heat-wave duration (`Message Timestamp`) | X | |
| 5 | Sensor | Sensor identity (`sensor_ID`, from file name) | X | |
| 6 | | Sensor health (`BatteryVoltage`) | X | |
| 7 | | Exact location (GPS / address) | | X |
| 8 | | Mounting type (tree / lantern, indoor / outdoor) | | X |
| 9 | Regional weather | Solar radiation | | X |
| 10 | | Wind speed | | X |
| 11 | | Regional reference temperature (KNMI) | | X |
| 12 | Location / street | Tree cover / green area | | X |
| 13 | | Paved (impervious) surface | | X |
| 14 | | Building density / street width | | X |
| 15 | | Distance to water | | X |
| 16 | | Neighbourhood type (inner city / green / disadvantaged) | | X |
| 17 | Home / building | Building characteristics (year, insulation, floor, orientation) | | X |
| 18 | Resident | Behaviour (windows, fan, cooking) | | X |

*Table 2. Data Availability*

**Data Availability is 6 / 18 = 33 %.**

**Explanation.** The dataset has 32,000 measurements from 8 sensors in Middelburg, taken every ~30 minutes between 30 April and 1 August 2026 (sensor 004 only starts on 27 May). It only describes *what* the air is like at the sensor: temperature, humidity, pressure and time. It does not describe *why* a location is hot. The main causal factors from the business hypothesis (greenery, paving, building form, distance to water, solar radiation and wind) are all missing, and so is the exact location of each sensor. As a result:

- We can describe and classify heat stress per sensor and per hour, and compare the 8 sensors with each other (for example, sensor 004 has a clearly higher mean temperature of 21.1 °C against about 19.3 °C for the others).
- We **cannot** yet explain the differences or predict heat stress for places without a sensor.
- Several missing factors can be added from open data once the sensor locations are known: KNMI station Vlissingen (radiation, wind, temperature), BGT / 3D BAG / AHN (green, paving, buildings) and CBS (neighbourhood type, aggregated). This is the most important next step for data collection.
- Building characteristics and resident behaviour stay unavailable on purpose (privacy, data minimisation – see Business Knowledge).

---

## 3. Quantification of Success

### Data Mining Goal

The primary data mining goal is to develop a **classification model** that predicts the **heat-stress category** of each sensor location for the coming hours (e.g. 3 hours ahead), based on recent sensor measurements and time features. Later, KNMI weather and location features will be added.

Because the dataset has no solar radiation or wind, the full UTCI cannot be computed yet. As a temporary target we use the **Humidex**, calculated from `Temperature1` and `Humidity1` and divided into the standard categories:

| Humidex | Category | Share of measurements |
|---|---|---:|
| < 30 | No discomfort | 83.4 % (26,693) |
| 30 – 34 | Some discomfort | 11.1 % (3,558) |
| 35 – 39 | Great discomfort | 3.8 % (1,228) |
| 40 – 45 | Dangerous | 1.4 % (458) |
| ≥ 46 | Heat stroke imminent | 0.2 % (63) |

The classes are strongly **imbalanced**: a model that always predicts "no discomfort" already scores 83 % accuracy, yet it misses every dangerous moment. Accuracy alone is therefore a misleading metric here.

To avoid **data leakage**, the temperature and humidity *at the predicted moment* are not used as features, because the target is calculated from them. Only values from *before* the prediction moment (lags, e.g. the last 3–24 h) and time features are used.

Performance will be measured by **recall on the heat-stress classes ("great discomfort" and higher)** and by the **macro-averaged F1 score**. This is crucial for the business objective because it focuses on *not missing dangerous heat*. For vulnerable residents and the GGD, a missed heat-stress hour (false negative) is worse than an unnecessary warning (false positive). Macro F1 makes sure that the rare but important classes count as much as the common "no discomfort" class, and precision is still watched so that warnings remain trusted.

### Performance Metrics

1. **Estimated accuracy in population** will be measured by **macro F1 and recall of the heat-stress classes on data the model has not seen**, using
   - a **time-based split**: train on May–June, test on July, so the model is tested on future data and on the hottest period, and
   - **leave-one-sensor-out cross-validation**: train on 7 sensors and test on the 8th, which estimates how well the model generalises to a new location.

   Target: recall ≥ 0.80 for "great discomfort" and higher, macro F1 ≥ 0.70.

2. **Relative accuracy to current system** will be measured by comparing the model with two baselines on the same test set:
   - **Majority baseline** – always "no discomfort" (83 % accuracy, recall 0 for heat stress).
   - **Current practice / persistence baseline** – a city-wide rule like the Nationaal Hitteplan (one value for the whole city), or "same category as the same hour yesterday".

   The model is only useful if it beats the best baseline by at least **10 percentage points in macro F1** and finds heat-stress hours the city-wide rule misses.

3. **Overall confidence in model performance** will be measured by
   - the **spread over cross-validation folds** (mean ± standard deviation, or a bootstrap 95 % confidence interval of macro F1),
   - **per-sensor / per-neighbourhood recall**: the difference between the best and worst location should be ≤ 0.10, so the model is not only good where the data is good (fairness, see value tension Fairness ↔ Accuracy), and
   - **calibration of predicted probabilities** (Brier score / reliability plot), so planners can trust the stated uncertainty (Business Logic: SOME cases).

   With only 8 sensors and one summer of data, confidence will be limited. This must be reported to the municipality together with the predictions.
