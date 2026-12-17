# Paired mmWave Radar and ECG Dataset

## Overview

This dataset contains **92 synchronized 60-second paired millimeter-wave (mmWave) radar and electrocardiogram (ECG) records** from **eight participants (`S1`–`S8`)**, corresponding to **826 valid 20-second evaluation windows** stepped every 5 seconds.

- **Resting (`rest`, 53 records)**: Seated resting tests across all eight participants (`S1`–`S8`), consisting of 32 baseline records (`S1-1` to `S8-4`) and 21 additional resting records from `S2`–`S4`.
- **Paced breathing (`paced`, 18 records)**: Guided paced-breathing tests completed by `S2` (10), `S3` (4), and `S4` (4).
- **Intermittent speech (`speech`, 21 records)**: Speaking tests completed by `S2` (10), `S3` (5), and `S4` (6), in which the participant spoke continuously for about 10 seconds starting near 30 seconds and remained quiet for the rest of each 60-second record.

## Files and Naming

| Directory / File | Description |
| --- | --- |
| `radar_32x60s/` | 32 baseline resting radar ADC binary files (`S1-1.bin` to `S8-4.bin`, from `S1.zip`–`S8.zip`) |
| `ecg_32x60s/` | 32 paired baseline resting ECG CSV files (`S1-1.csv` to `S8-4.csv`, from `S1.zip`–`S8.zip`) |
| `radar_60x60s/` | 60 multi-scenario radar ADC binary files (`S<id>_<condition>_<index>.bin`, from `S2_rest.zip`–`S4_speech.zip`) |
| `ecg_60x60s/` | 60 paired multi-scenario ECG CSV files (`S<id>_<condition>_<index>.csv`, from `S2_rest.zip`–`S4_speech.zip`) |
| `metadata.csv` | Complete 92-record index with scenario labels, original evaluation IDs, archive names, sampling counts, byte sizes, and SHA-256 checksums |

Records are paired by filename stem within their corresponding batch directories (for example, `radar_32x60s/S1-1.bin` with `ecg_32x60s/S1-1.csv`, and `radar_60x60s/S2_speech_01.bin` with `ecg_60x60s/S2_speech_01.csv`).

### `metadata.csv` Columns

- `record_id`: Standardized record identifier used in the release directories (`S1-1`..`S8-4` for the 32 baseline resting records; `S2_rest_01`..`S4_speech_06` for the 60 multi-scenario records).
- `participant_id`: Subject ID (`S1`–`S8`).
- `condition`: Acquisition scenario (`rest`, `paced`, or `speech`).
- `batch`: Source acquisition batch (`old32`, `new30`, or `latest30`).
- `source_record_id`: Original record identifier used in the paper evaluation scripts (e.g., `old32_S1-1`, `new30_shuohua_01_a`, `latest30_speech_141603_a`).
- `archive_name`: Release ZIP archive containing the pair.
- `duration_s`, `radar_frame_rate_hz`, `radar_frames`, `ecg_sampling_rate_hz`, `ecg_samples`, `valid_reference_windows`: Nominal duration, sampling settings, sample/frame counts, and valid 20-s evaluation windows.
- `radar_bytes`, `ecg_bytes`, `radar_sha256`, `ecg_sha256`: Exact byte sizes and SHA-256 checksums for integrity verification.

## Radar Data

Radar echoes were collected using a **77-GHz TI IWR1843** FMCW radar with a **DCA1000** real-time data capture board. Each `.bin` file contains **184,320,000 bytes** of headerless raw ADC data.

| Parameter | Value |
| --- | --- |
| Radar | TI IWR1843 (77 GHz) + DCA1000 |
| Transmit / Receive channels | 3 TX / 4 RX (12 virtual array elements) |
| TDM cycles per frame | 1 |
| Chirp slope | 65.033 MHz/µs |
| ADC sampling rate | 5 MHz |
| Effective bandwidth / Range resolution | 3.33 GHz / 4.5 cm |
| ADC representation | Complex signed 16-bit samples |
| ADC samples per chirp | 256 |
| Frame rate | 250 frames/s |
| Frames per record | 15,000 |
| Nominal record duration | 60 s |

BIN files contain no embedded acquisition header. An ADC decoder matching the TI IWR1843 / DCA1000 raw binary layout and the parameters above should accompany any processing code.

## ECG Data

Synchronized reference ECG data were recorded using a **TI ADS1292**-based acquisition board hardware-triggered for time synchronization with the radar at **250 Hz**. Each CSV contains a header row followed by the sampled waveform (`t = sample_index / 250`, starting at zero):

- 89 of the 92 CSV files contain **15,000 samples** (60.0 s).
- 3 resting files in the `latest30` batch contain **14,978–14,998 samples** (exact counts are recorded in `metadata.csv`).

| Column | Description |
| --- | --- |
| `Raw_ECG` | Raw ECG device output |
| `Filtered_ECG` | Filtered ECG device output |
| `Heart_Rate_BPM` | Device-provided heart rate in beats per minute |

ECG waveform amplitudes are retained in the device's native numerical scale; no conversion to millivolts is specified. Device-provided `Heart_Rate_BPM` is not independently validated ground truth, and zero entries should not be interpreted as a physiological heart rate of zero. In the paper evaluation, reference heart rate per 20-s window is derived from valid R-R intervals of the ECG waveform.

## Download

All 92 paired records are distributed across **17 ZIP archives** attached to [Release v1.0.0](https://github.com/hhh666sj/mmwave-radar-ecg-dataset/releases/tag/v1.0.0) (Git LFS is not required; the Git repository hosts documentation and `metadata.csv` only).

| Archive | Subject | Condition | Paired Records | Extracted Subdirectories |
| --- | --- | --- | --- | --- |
| `S1.zip` | S1 | `rest` | 4 | `radar_32x60s/`, `ecg_32x60s/` |
| `S2.zip` | S2 | `rest` | 4 | `radar_32x60s/`, `ecg_32x60s/` |
| `S3.zip` | S3 | `rest` | 4 | `radar_32x60s/`, `ecg_32x60s/` |
| `S4.zip` | S4 | `rest` | 4 | `radar_32x60s/`, `ecg_32x60s/` |
| `S5.zip` | S5 | `rest` | 4 | `radar_32x60s/`, `ecg_32x60s/` |
| `S6.zip` | S6 | `rest` | 4 | `radar_32x60s/`, `ecg_32x60s/` |
| `S7.zip` | S7 | `rest` | 4 | `radar_32x60s/`, `ecg_32x60s/` |
| `S8.zip` | S8 | `rest` | 4 | `radar_32x60s/`, `ecg_32x60s/` |
| `S2_rest.zip` | S2 | `rest` | 10 | `radar_60x60s/`, `ecg_60x60s/` |
| `S2_paced.zip` | S2 | `paced` | 10 | `radar_60x60s/`, `ecg_60x60s/` |
| `S2_speech.zip` | S2 | `speech` | 10 | `radar_60x60s/`, `ecg_60x60s/` |
| `S3_rest.zip` | S3 | `rest` | 6 | `radar_60x60s/`, `ecg_60x60s/` |
| `S3_paced.zip` | S3 | `paced` | 4 | `radar_60x60s/`, `ecg_60x60s/` |
| `S3_speech.zip` | S3 | `speech` | 5 | `radar_60x60s/`, `ecg_60x60s/` |
| `S4_rest.zip` | S4 | `rest` | 5 | `radar_60x60s/`, `ecg_60x60s/` |
| `S4_paced.zip` | S4 | `paced` | 4 | `radar_60x60s/`, `ecg_60x60s/` |
| `S4_speech.zip` | S4 | `speech` | 6 | `radar_60x60s/`, `ecg_60x60s/` |

Extract all 17 ZIP archives into the same root directory containing `metadata.csv`. The full extracted dataset occupies approximately **17.0 GB** (16.96 GB / 15.8 GiB).

## Use and Citation

This repository contains dataset files, metadata, and acquisition documentation. A dataset reuse license and final paper citation will be added upon publication; public availability alone does not grant unrestricted reuse rights.
