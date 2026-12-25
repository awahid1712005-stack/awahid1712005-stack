## Hi, I'm Abdul Wahid

I'm a final-year electrical engineering student at NUST SEECS (National University of Sciences
and Technology, School of Electrical Engineering and Computer Science), Pakistan. I work on
**wireless communications, signal processing and machine learning for embedded devices**.

My final year project studies deep learning for the physical layer of wireless systems:
neural receivers for 5G NR (New Radio) orthogonal frequency-division multiplexing (OFDM),
radio frequency (RF) fingerprinting, and running these models on an NVIDIA Jetson.

### Research projects

| Repository | Summary |
|---|---|
| [rf-fingerprinting-session-split](https://github.com/awahid1712005-stack/rf-fingerprinting-session-split) | RF fingerprinting of 10 identical-model transmitters, tested on recording sessions the model never saw. PyTorch port of the Jian et al. 2020 CNN, a seeded Sionna dataset, dataset builders in MATLAB and GNU Octave, and an ORACLE-style simulator. Includes unknown-device, spoofing and replay attacks. Up to 100% accuracy when 10 high-SNR packets are combined |
| [5g-neural-receiver-channel-estimation](https://github.com/awahid1712005-stack/5g-neural-receiver-channel-estimation) | Neural receiver vs. least squares (LS) and linear minimum mean square error (LMMSE) channel estimation on 3GPP channel models in Sionna. About 2 dB less Eb/N0 than LS at 10% block error rate, exported to ONNX for the Jetson |
| [karachi-unpaved-roads](https://github.com/awahid1712005-stack/karachi-unpaved-roads) | Predicting which untagged minor roads in Karachi are unpaved from OpenStreetMap, Sentinel-2 and other satellite data with LightGBM. AUPRC 0.746 (19x over random) on held-out 2 km areas, and 97.7% precision in the top 1% on held-out tagged roads |

### Team project

| Repository | Summary |
|---|---|
| [Driver-Drowsiness](https://github.com/fahadnaseerhs/Driver-Drowsiness) | Real-time driver drowsiness monitor on a Jetson Orin Nano. I worked on face and landmark detection (SG-1) and on deploying the system on the Jetson Orin Nano |

### Coursework

| Repository | Summary |
|---|---|
| [harris-corner-detection](https://github.com/awahid1712005-stack/harris-corner-detection) | Harris, Shi–Tomasi and det/trace corner detectors compared under controlled experiments, with precision, recall, F1 and runtime |
| [ml-coursework](https://github.com/awahid1712005-stack/ml-coursework) | Machine learning from scratch in NumPy (regression, SVM, neural networks) and a TinyML model quantised to int8 with TensorFlow Lite |
| [signal-processing-matlab](https://github.com/awahid1712005-stack/signal-processing-matlab) | MATLAB labs: FIR and IIR filter design, frequency response, sampling, PCM and second-order control systems |

### Tools

**Wireless and signal processing:** Sionna · MATLAB (WLAN, Communications and Signal Processing Toolboxes) · GNU Octave

**Machine learning:** PyTorch · TensorFlow / TFLite · scikit-learn · LightGBM · ONNX · NumPy

**Data and vision:** GeoPandas / OSMnx · Google Earth Engine · OpenCV

**Hardware and workflow:** NVIDIA Jetson Orin Nano · Python · Git

### Interests

Wireless physical-layer machine learning · channel estimation · RF fingerprinting · edge AI and model compression
