# Reactor Core Degradation Simulation & Wavelet Analysis


**GitHub Repository Topics**

`python` `signal-processing` `wavelet-transform` `structural-health-monitoring` `simulation` `pywavelets` `nuclear-engineering` `data-visualization` `numpy` `predictive-maintenance` `shm`

**SEO & Documentation Keywords**

Python, Discrete Wavelet Transform, DWT, PyWavelets, Structural Health Monitoring, Reactor Core Simulation, Damage Detection, Matplotlib Visualization, Signal Degradation, Material Stress Analysis, Predictive Maintenance, Synthetic Data Generation.

**Hashtags**

#Python #SignalProcessing #Wavelets #DataScience #Engineering #Simulation #NuclearEngineering #PyWavelets #NumPy #StructuralHealthMonitoring

This project simulates structural degradation in a hypothetical reactor core over time. It generates synthetic sensor signals representing various stress factors (thermal, corrosion, radiation) and applies **Discrete Wavelet Transform (DWT)** to quantify damage severity.

## 📋 Overview

The script models a reactor core as a collection of spatial nodes. For each "epoch" (time step), specific damage types are applied to the signal data associated with these nodes. The code then:
1.  **Simulates Signals:** Generates 1D data arrays representing sensor readings under specific stress conditions.
2.  **Analyzes Damage:** Uses the Daubechies wavelet (`db4`) to decompose the signal. The mean of the detail coefficients is calculated to act as a "Damage Coefficient."
3.  **Visualizes Results:** Generates 2D heatmaps of the reactor nodes and a trend line of degradation over time.

## 🛠 Dependencies

To run this script, you need Python installed along with the following libraries:

*   **NumPy:** For matrix operations and signal generation.
*   **PyWavelets (`pywt`):** For performing the Wavelet Transform.
*   **Matplotlib:** For plotting and saving visualizations.
*   **OS:** Standard library for directory management.

### Installation
You can install the required packages via pip:

```bash
pip install numpy matplotlib PyWavelets
```

## 🚀 Usage

1.  Save the script to a file (e.g., `reactor_simulation.py`).
2.  Run the script:
    ```bash
    python reactor_simulation.py
    ```
3.  The script will create a folder named **`damage_visualizations`** in the same directory.
4.  Check the console for progress updates on generated plots.

## ⚙️ How It Works

### 1. Damage Simulation (`simulate_damage`)
The script generates synthetic signals based on specific damage types:
*   **Thermal:** Amplitude reduction in specific zones.
*   **Corrosion:** Linear signal decay (simulating material loss).
*   **Transmutation:** Randomized scaling factors.
*   **Fatigue/Vibration:** Sinusoidal patterns added to the signal.
*   **Radiation Swelling:** Linear baseline shift.
*   **Combined Stress:** A mix of fatigue, corrosion, and swelling.

### 2. Wavelet Analysis (`wavelet_damage_analysis`)
*   **Wavelet:** `db4` (Daubechies 4).
*   **Level:** 4 decomposition levels.
*   **Metric:** The script calculates the mean of the absolute values of the **detail coefficients**. High-frequency changes (abrupt changes in the signal caused by simulated damage) result in higher coefficients, interpreted here as higher damage.

### 3. Simulation Schedule (`simulate_degradation`)
The simulation runs for **10 Epochs**, changing the stressor type as time progresses:
*   **Epoch 0-2:** Thermal Stress
*   **Epoch 3-5:** Transmutation
*   **Epoch 6-7:** Corrosion
*   **Epoch 8+:** Combined Stress (High damage expected)

## 📂 Output

All outputs are saved to the `damage_visualizations/` folder.

| File Name | Description |
| :--- | :--- |
| `epoch_1.png` to `epoch_10.png` | **Scatter Plots:** Top-down (2D) view of the 3D reactor nodes. Color intensity indicates the Damage Coefficient calculated for that specific node at that time. |
| `damage_trends.png` | **Line Graph:** Shows the progression of the **Average** and **Maximum** damage across the entire core over the 10 epochs. |

## 📊 Interpreting the Results

*   **Low Damage Coefficient:** Indicates the signal was mostly smooth (healthy state).
*   **High Damage Coefficient:** Indicates the signal contained significant irregularities, noise, or abrupt shifts (damaged state).
*   **Trends:** You should observe a distinct jump in the `damage_trends.png` plot starting at Epoch 8, where "Combined Stress" is applied, representing a critical system state.

## 🤝 Contributing

Feel free to modify the `simulate_damage` function to add new stress types or adjust the `wavelet` parameters to test different signal processing techniques (e.g., using `sym5` or `coif1`).
