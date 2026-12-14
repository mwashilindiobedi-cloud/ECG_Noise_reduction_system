
# ECG Signal Noise Reduction System
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/wigilyanyanda-boop/ECG-Noise-Reduction-System/blob/main/ECG_Noise_Reduction_System.ipynb)

## Project Title

Design and Implementation of a Low-Cost ECG Signal Noise Reduction System Using Digital Signal Processing.

## Institution

Dar es Salaam Institute of Technology (DIT)

Biomedical Engineering

## Project Overview

This project implements a low-cost, software-based ECG signal noise reduction system using Python, Google Colab and Digital Signal Processing techniques.

The system acquires recorded or synthetic ECG signals, introduces controlled noise, analyzes frequency components and applies digital filters to reduce unwanted interference.

## System Features

- Recorded and synthetic ECG signal acquisition
- Baseline wandering simulation
- 50 Hz power line interference simulation
- High-frequency noise simulation
- Adjustable noise amplitudes
- Fast Fourier Transform (FFT)
- Butterworth high-pass filtering
- Notch filtering
- Butterworth low-pass filtering
- Interactive graphical user interface
- Signal-to-Noise Ratio (SNR) evaluation
- Root Mean Square Error (RMSE) evaluation
- CSV results export

## Technologies Used

- Python
- Google Colab
- NumPy
- SciPy
- Matplotlib
- Pandas
- Gradio

## System Architecture

Original ECG → Noise Addition → Noisy ECG → FFT Analysis → High-Pass Filter → Notch Filter → Low-Pass Filter → Filtered ECG → Performance Evaluation

## How to Run

1. Open the project notebook in Google Colab.
2. Connect to the runtime.
3. Run all code cells.
4. Open the generated Gradio application link.
5. Select the ECG source.
6. Adjust the noise amplitudes.
7. Click PROCESS ECG SIGNAL.
8. View the graphs and performance results.
9. Download the processed ECG data.

## Project Objectives

The main objective is to develop an affordable ECG noise reduction system that demonstrates the application of digital signal processing in biomedical engineering.

## Developer
obedi mwashilindi and Project Team

Dar es Salaam Institute of Technology

## Disclaimer

This system is an educational biomedical engineering prototype. It is not a clinically validated medical device and must not be used for clinical diagnosis.
