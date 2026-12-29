# RSA Scaling & Noise Benchmark (Quantum Emulation & Hardware)

An experimental quantum computing project evaluating how far current quantum hardware and noisy simulations are from factoring RSA-scale keys. It combines **qubit-scaling emulations** (ideal vs. noisy backends) with a **5-qubit optimized execution** tested on the quantum computer at **Politecnico di Torino**.

## Overview
Breaking RSA via Shor-style quantum factoring demands fault-tolerant registers and deep circuits far beyond NISQ capabilities. This repository provides:
* **Scaling & Noise Emulation:** Progressive qubit scaling comparing noiseless simulations against noise models to highlight fidelity decay and resource gaps.
* **Hardware Validation (5-Qubit Optimized):** A reduced, gate-optimized routine tailored to fit a 5-qubit processor at Politecnico di Torino, isolating real-world decoherence and readout constraints.

## Key Features
* **Ideal vs. Noisy Comparisons:** Side-by-side runs tracking how noise alters output distributions as qubit count grows.
* **Hardware-Aware Optimization:** Circuit simplification and qubit mapping for the 5-qubit target at Politecnico di Torino.
* **Reproducible Metrics:** Scripts and logs capturing circuit depth, shot counts, and fidelity/success trends.

## Tech Stack
* **Language:** Python
* **Quantum Framework:** `[es. Qiskit / Qiskit Aer]` (replace with the SDK used for PoliTo's backend)
* **Scientific Stack:** `numpy`, `matplotlib`

## How to Run (Google Colab)
You can run the simulations directly in your browser using **Google Colab** without installing anything on your computer:

1. **Download the file:** Download the `.ipynb` notebook from this repository (click on the file, then click the **Download** icon in the top-right corner).
2. **Open Google Colab:** Go to [colab.research.google.com](https://colab.research.google.com/) and sign in with a Google account.
3. **Upload the notebook:** In the popup window, select the **Upload** tab (or click **File → Upload notebook** from the top menu) and choose the `.ipynb` file you just downloaded.

> **Note on Hardware Testing:** The section for running directly on the real quantum hardware **will not work** out of the box because it requires authorized access to the Politecnico di Torino quantum computer, which is not available to public users. Only the ideal and noisy simulations run directly on Google Colab.