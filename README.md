# Smart Building Analytics

A study of indoor conditions, energy use and thermal comfort in a 7-floor office building with 33 zones, using the [CU-BEMS dataset](https://www.kaggle.com/datasets/claytonmiller/cubems-smart-building-energy-and-iaq-data) (Chulalongkorn University, Bangkok, licence CC BY-SA 4.0). The data covers 18 months, July 2018 to December 2019.

## How to run

1. Download the dataset and unzip the 14 CSV files into a folder named `data`.
2. Install the libraries: `pip install -r requirements.txt`
3. Open `smart_building_analysis.ipynb` and run all cells.

Tables and charts are saved in the `outputs` folder.

## Method

| Step | What is done |
|---|---|
| Cleaning | Remove impossible sensor values, then average minute readings into hours |
| Daily summary | Energy, temperature and humidity for each zone and day (`daily_zone_summary.csv`) |
| Patterns | Monthly energy, weekday and weekend daily profiles, load by zone |
| Comfort | Fanger PMV and PPD (ISO 7730) for working hours, written in Python and checked against three ISO reference cases |
| Prediction | Linear regression and random forest for hourly AC power and next-hour temperature, trained on July 2018 to September 2019 and tested on October to December 2019 |
| Cooling strategies | Comfortable temperature range with and without fans, after-hours AC use, AC use in zones that are already too cool |

## Results

**Energy.** Air conditioning takes 52.6% of metered energy, lighting 36.1% and plug loads 11.3%.

**Comfort** (58,683 working zone-hours):

| Too cool | Comfortable | Too warm | Average PPD |
|---|---|---|---|
| 67.2% | 22.8% | 10.0% | 36.1% |

**Prediction** (MAE is the average error, lower is better):

| Target | Model | MAE | R² |
|---|---|---|---|
| AC power (kW) | Same hour last week (baseline) | 1.953 | 0.636 |
| AC power (kW) | Linear regression | 2.474 | 0.718 |
| AC power (kW) | Random forest | 1.586 | 0.780 |
| Temperature (°C) | No change (baseline) | 0.576 | 0.753 |
| Temperature (°C) | Linear regression | 0.656 | 0.829 |
| Temperature (°C) | Random forest | 0.235 | 0.956 |

The random forest beats the baseline on both targets. Linear regression has a larger average error than the simple baseline in both cases, even though its R² is higher.

The temperature model uses the current readings, the temperature one, two and 23 hours earlier, and AC use at the same hour the day before. Adding that history lowered the random forest's error from 0.295 to 0.235 °C. The same idea did little for day-ahead AC power, because the data has no outdoor weather, occupancy or thermostat settings to explain changes from one day to the next.

**Cooling strategies.**

- At 63% humidity, still air is comfortable from 23.7 to 26.5 °C. With fans moving air at 0.4 m/s the range shifts to 25.5 to 27.8 °C, so a warmer AC setting combined with fans is worth a trial.
- Since most working hours come out as too cool, raising the temperature setting in those zones is the first thing to test. In zones with sensors, 88.3% of working-hour AC energy was used while the zone was below the comfort range.
- Outside office hours (weekends, before 07:00, from 19:00) AC used 425.9 MWh, which is 25.5% of AC energy. Zone F1-z2 alone accounts for 340.4 MWh of it, so find out why that unit runs at night before changing anything else.

## Limitations

- Only 24 of the 33 zones have temperature and humidity sensors. Floor 1 has none, so it is left out of the comfort results.
- Radiant temperature, air speed, metabolic rate and clothing were not measured. The values used are assumptions, and they change the answer a lot: with clothing of 0.7 clo instead of 0.5, the too-cool share falls from 67.2% to 51.2%. No occupant survey is available to confirm either figure.
- The 88.3% figure is energy used under a condition, not energy that can be saved. The project does not estimate savings from any strategy.
- Environmental readings are present for only about 30 to 40% of hours in 2018 and 70 to 80% in 2019. Some AC meters also have gaps, so energy totals are lower than the true values.
- `2019Floor6.csv` stops on 22 October 2019 in the file published on Kaggle.
- Public holidays are counted as working days.
- There is no outdoor weather data, which limits how well AC power can be predicted.
- The fan result applies the basic PMV formula at a higher air speed. A proper design check for elevated air speed would follow the method in ASHRAE Standard 55.
