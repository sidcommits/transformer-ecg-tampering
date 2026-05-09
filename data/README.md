# Dataset

## Example Files (Included)

This repository includes empty template files for one example subject (`S35`) across all 8 activities. Each file contains only the column headers and units row — no signal data — to demonstrate the expected file format and directory layout.

| File | Activity |
|---|---|
| `sitting/S35_SI.csv` | Sitting |
| `standing/S35_ST.csv` | Standing |
| `walking/S35_W.csv` | Walking |
| `running/S35_R.csv` | Running |
| `stairs_up/S35_CSU.csv` | Climbing Stairs Up |
| `stairs_down/S35_CSD.csv` | Climbing Stairs Down |
| `skipping/S35_SK.csv` | Skipping |
| `badminton/S35_BAD.csv` | Badminton Simulation |

## File Format

Each CSV has **20 columns** and a two-row header (column names + units):

| Column | Unit | Description |
|---|---|---|
| `Timestamp_CAL` | ms | Absolute timestamp from sensor |
| `Accel_LN_X/Y/Z_CAL` | m/s² | Low-noise accelerometer (3-axis) |
| `Accel_WR_X/Y/Z_CAL` | m/s² | Wide-range accelerometer (3-axis) |
| `Gyro_X/Y/Z_CAL` | deg/s | Gyroscope (3-axis) |
| `Mag_X/Y/Z_CAL` | local_flux | Magnetometer (3-axis) |
| `ECG_LL-RA_24BIT_CAL` | mV | ECG lead LL–RA (primary) |
| `ECG_LA-RA_24BIT_CAL` | mV | ECG lead LA–RA |
| `ECG_Vx-RL_24BIT_CAL` | mV | ECG lead Vx–RL |
| `ECG_LL-LA_24BIT_CAL` | mV | ECG lead LL–LA |
| `Pressure_BMP180_CAL` | kPa | Barometric pressure |
| `Temperature_BMP180_CAL` | °C | Ambient temperature |
| `System_Timestamp_Plot_Zeroed_CAL` | ms | Zeroed system timestamp |

**Sampling rate:** 512 Hz · **Sensor:** Shimmer3 ECG module

## Real Dataset

The actual research dataset (54 participants, ~8 activities each) is **not publicly available** due to participant privacy and consent constraints. For research collaboration or dataset access inquiries, contact via [GitHub](https://github.com/sidcommits).

## Directory Layout

```
data/
├── sitting/        S<id>_SI.csv
├── standing/       S<id>_ST.csv
├── walking/        S<id>_W.csv
├── running/        S<id>_R.csv
├── stairs_up/      S<id>_CSU.csv
├── stairs_down/    S<id>_CSD.csv
├── skipping/       S<id>_SK.csv
└── badminton/      S<id>_BAD.csv
```
