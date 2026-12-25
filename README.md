### ▶ Signal lab — these projects, interactive

Turn the knobs: the 555 oscillator, PID tuning, the ECG filter chain and the buck-converter ripple budget, all solved live in the browser from the constants in these repositories.

https://claude.ai/artifact/EdNNp7wy1TtbLMXJAwJMc7

---

## 📊 Data & medical imaging

| Project | What it shows |
|---|---|
| **[Data Analytics Portfolio](https://github.com/GSKverse/data-analytics-portfolio)** | MTBF, availability and repair-cost analysis of 120 hospital devices — SQL (CTEs, window functions), Python, Power BI DAX, Tableau LOD |
| **[Biomedical Imaging Projects](https://github.com/GSKverse/biomedical-imaging-projects)** | Rician-noise denoising and lesion segmentation on a Shepp-Logan phantom; 600-run robustness study |

<p>
  <a href="https://github.com/GSKverse/data-analytics-portfolio"><img src="https://raw.githubusercontent.com/GSKverse/data-analytics-portfolio/main/images/mtbf_by_device.svg" width="49%" alt="MTBF by device type"/></a>
  <a href="https://github.com/GSKverse/biomedical-imaging-projects"><img src="https://raw.githubusercontent.com/GSKverse/biomedical-imaging-projects/main/images/dice_vs_noise.svg" width="49%" alt="Dice vs noise"/></a>
</p>

## ⚡ Electronics & communication (ECE)

Analogue design, embedded C++ and control. **Every sketch is compiled by GitHub Actions on each push.**

| # | Project | Summary |
|---|---|---|
| `ECE-01` | **[555 Astable Oscillator & Arduino Frequency Meter](https://github.com/GSKverse/ece-01-555-astable-frequency-meter)** | A classic NE555 square-wave oscillator, measured live by an interrupt-driven Arduino frequency and duty-cycle meter. |
| `ECE-02` | **[555 Monostable Timer & Pulse-Width Verifier](https://github.com/GSKverse/ece-02-555-monostable-precision-timer)** | A push-button NE555 one-shot timer, characterised by an Arduino that measures every pulse and keeps running statistics. |
| `ECE-03` | **[Ultrasonic Parking Assistant](https://github.com/GSKverse/ece-03-ultrasonic-parking-assistant)** | HC-SR04 time-of-flight ranging with median filtering, temperature-compensated sound speed, LED bar and a proximity buzzer. |
| `ECE-04` | **[DHT22 Weather Station & Data Logger](https://github.com/GSKverse/ece-04-dht22-weather-station)** | Temperature and humidity with derived dew point and heat index, min/max tracking, 10-minute trend and CSV logging. |
| `ECE-05` | **[Automatic Street Light Controller](https://github.com/GSKverse/ece-05-automatic-street-light)** | LDR light sensing with moving-average filtering, hysteresis and minimum hold time, so the lamp switches cleanly at dusk and dawn. |
| `ECE-06` | **[PID Line-Following Robot](https://github.com/GSKverse/ece-06-pid-line-follower-robot)** | Five-sensor IR array, auto-calibration, weighted line position and a 500 Hz PID loop driving an L298N H-bridge. |
| `ECE-07` | **[Bluetooth Home Automation Controller](https://github.com/GSKverse/ece-07-bluetooth-home-automation)** | A 4-channel relay controller with a text command protocol over HC-05 Bluetooth, EEPROM state recovery and manual override. |
| `ECE-08` | **[RFID Door Access Control System](https://github.com/GSKverse/ece-08-rfid-access-control)** | MFRC522 card reader with EEPROM-stored user database, master-card enrolment, servo lock, auto-relock and brute-force lockout. |
| `ECE-09` | **[Dual-Axis Solar Tracker](https://github.com/GSKverse/ece-09-dual-axis-solar-tracker)** | Four-quadrant LDR sensing with proportional control, deadband, slew-rate limiting and night parking on two servo axes. |
| `ECE-10` | **[Smart Traffic Light Controller (FSM)](https://github.com/GSKverse/ece-10-traffic-light-fsm-controller)** | A table-driven finite-state machine for a two-way junction with interrupt pedestrian requests, audible walk signal and night flashing mode. |

## 🫀 Biomedical electronics

Sensor front-ends, biosignal processing and safety-critical design. Educational prototypes, not medical devices.

| # | Project | Summary |
|---|---|---|
| `BME-01` | **[Pulse Oximeter & Heart-Rate Monitor (MAX30102)](https://github.com/GSKverse/bme-01-max30102-pulse-oximeter)** | Red/IR photoplethysmography with ratio-of-ratios SpO₂ estimation, sliding-window analysis and finger detection. |
| `BME-02` | **[Single-Lead ECG Monitor with Real-Time QRS Detection](https://github.com/GSKverse/bme-02-ad8232-ecg-monitor)** | AD8232 front-end, 250 Hz digital filter chain (high-pass, 60 Hz notch, low-pass) and a Pan-Tompkins-style R-peak detector, validated in simulation. |
| `BME-03` | **[Non-Contact IR Thermometer with Fever Screening](https://github.com/GSKverse/bme-03-ir-thermometer-fever-screening)** | MLX90614 thermopile sensing, 16-sample averaging, skin-to-core calibration offset, ambient-range check and fever alerting. |
| `BME-04` | **[Wearable Fall-Detection System](https://github.com/GSKverse/bme-04-mpu6050-fall-detection)** | Three-stage free-fall → impact → lie-still detector on raw MPU-6050 data, with a wearer-cancel window before alerting. |
| `BME-05` | **[EMG Muscle Monitor & Myoelectric Gripper](https://github.com/GSKverse/bme-05-emg-myoelectric-gripper)** | Surface-EMG envelope normalised to %MVC by a two-step calibration, driving an LED bar and a servo gripper with hysteresis. |
| `BME-06` | **[Galvanic Skin Response Stress Monitor](https://github.com/GSKverse/bme-06-gsr-stress-monitor)** | Skin-conductance measurement with baseline learning, tonic/phasic decomposition and an SCR-rate arousal index. |
| `BME-07` | **[Smart Medication Dispenser with Adherence Logging](https://github.com/GSKverse/bme-07-smart-pill-dispenser)** | RTC-scheduled doses, servo carousel, persistent reminders, missed-dose detection and an EEPROM adherence log. |
| `BME-08` | **[IV Drip-Rate Monitor & Alarm](https://github.com/GSKverse/bme-08-iv-drip-rate-monitor)** | Optical drop counting on the drip chamber, drops/min to mL/h conversion, and occlusion, free-flow and rate-deviation alarms. |
| `BME-09` | **[Respiration-Rate Monitor with 555 Apnea Alarm](https://github.com/GSKverse/bme-09-respiration-monitor-555-apnea-alarm)** | Thermistor airflow sensing with drift removal and hysteresis breath detection; apnea enables an independent NE555 hardware alarm. |
| `BME-10` | **[ECG Patient Simulator for Equipment Testing](https://github.com/GSKverse/bme-10-ecg-patient-simulator)** | PQRST playback from flash through 62.5 kHz PWM, RC reconstruction and a 1000:1 divider: a bench tool for testing ECG monitors and their alarms. |

## 🎓 Academic projects

University projects, documented and re-implemented with reproducible code.

| # | Project | Summary |
|---|---|---|
| `UNI-01` | **[Semi-Closed Isokinetic Shoulder Exercise Device](https://github.com/GSKverse/uni-01-isokinetic-shoulder-rehab-device)** | Constant-velocity rehabilitation device with concentric and eccentric modes, a PI velocity loop and layered mechanical safety limits. |
| `UNI-02` | **[Spinal Cord Stimulator / Pacemaker Interference Study](https://github.com/GSKverse/uni-02-scs-pacemaker-interference-study)** | Quantitative simulation of whether SCS pulses can be oversensed by a demand pacemaker, and what pulse amplitude makes that happen. |
| `UNI-03` | **[Pressure-Relief Massage Bed Using Controlled Fluidic Movements](https://github.com/GSKverse/uni-03-pressure-relief-massage-bed)** | Eight fluid cells driven in alternating and travelling-wave patterns to keep tissue pressure below capillary closing pressure. |
| `UNI-04` | **[Heartbeat Analyser: IR Signal-Conditioning Circuit](https://github.com/GSKverse/uni-04-ir-heartbeat-analyser)** | IR photoplethysmography conditioned to a clean square wave by op-amp stages, with a digital back-end that measures rate, variability and rhythm. |
| `UNI-05` | **[Sensor-Triggered Automated Drug Delivery System](https://github.com/GSKverse/uni-05-automated-drug-delivery-system)** | Seizure-pattern detection driving a syringe pump, designed interlock-first: sustained-pattern detection, clinician abort window, dose lock-out and travel limits. |
| `UNI-06` | **[Dual-Rail Power Supply Using the 555 Timer](https://github.com/GSKverse/uni-06-555-dual-rail-power-supply)** | A 555 astable driving a charge-pump inverter to make a negative rail from a single supply, with an Arduino rail monitor measuring symmetry and load regulation. |
| `UNI-07` | **[Digital Buck Converter for an Implantable Device](https://github.com/GSKverse/uni-07-digital-buck-converter-implant)** | Closed-loop 3.7 V → 1.8 V converter simulation: soft start, load-step response, analytic ripple and a full loss budget. |
| `UNI-08` | **[Modular Heatmap Visualisation Framework](https://github.com/GSKverse/uni-08-modular-heatmap-framework)** | A three-layer Python framework (source → transform → renderer) so a new dataset never requires touching the rendering code. 9 unit tests. |
| `UNI-09` | **[Phytochemical Drug-Potential Prediction (Multimodal)](https://github.com/GSKverse/uni-09-phytochemical-drug-prediction)** | Fuses molecular descriptors computed from SMILES with ethnobotanical text. Includes the label-leakage failure found during development, and the fix. |

---

## 🛠️ Skills

- **Data & BI:** SQL · Python · R · Power BI · Tableau · Excel · Streamlit
- **Data engineering:** PySpark · Snowflake · Airflow · dbt · Databricks
- **AI / ML:** PyTorch · MONAI · scikit-learn · LangChain · RAG pipelines · ChromaDB
- **Embedded & analogue:** Arduino / AVR C++ · NE555 · op-amp signal conditioning · PID control · I²C / SPI / UART
- **Biosignals:** ECG · PPG / SpO₂ · EMG · EDA · respiration · medical image processing
- **Medical devices & quality:** ISO 13485 · FDA 21 CFR 820 · CAPA · NCR · DHR · GDP · Six Sigma Yellow Belt
- **Clinical equipment:** CT · Ultrasound · X-ray · Fluoroscopy · Ventilators · Patient monitors
- **Engineering tools:** MATLAB · NI Multisim · Git / GitHub Actions
