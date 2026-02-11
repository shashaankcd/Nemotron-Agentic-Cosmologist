# 🌌 Nemotron Agentic Cosmologist: A Relativistic Benchmark

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Model](https://img.shields.io/badge/Model-NVIDIA_Nemotron_Mini_4B-76B900)
![Physics](https://img.shields.io/badge/Physics-Relativistic_Doppler-red)
![Status](https://img.shields.io/badge/Benchmark-Success-brightgreen)

**Can a Small Language Model (SLM) detect the breakdown of Newtonian Physics?**

This project introduces a **Physics-Based Reasoning Benchmark** for AI Agents. We simulated a universe of **1,000,000 galaxies** to stress-test the "Agentic" capabilities of **NVIDIA Nemotron-Mini-4B**.

![3D Universe Map](./universe_3d_map.png)
*Figure 1: 3D Visualization of the simulated universe (1M galaxies). Red points indicate recession (Redshift), while Blue points indicate approach (Blueshift).*

## 🧪 The Scientific Challenge
Standard AI benchmarks focus on math or logic puzzles. We wanted to test **Scientific Reasoning** across physical regimes.

1.  **The Simulation:** We generated 1,000,000 galaxies using `NumPy`, modeling **Hubble Expansion** ($v=H_0d$) and randomized **Peculiar Motion Vectors**.
2.  **The Physics:** The ground truth velocities were calculated using Einstein's **Relativistic Doppler Formula**:
    $$1 + z = \sqrt{\frac{1+\beta}{1-\beta}}$$
3.  **The Test:** We deployed Nemotron-Mini-4B as an **Agent** to analyze spectral lines and calculate recession velocities.

## 📊 Results: The Stress Test
We designed the benchmark to trap the Agent into using a standard Newtonian approximation ($v=cz$), which is valid only at low speeds.

### Phase 1: The Newtonian Breakdown
When the Agent used a standard linear tool, the benchmark immediately detected the error. At high recession velocities ($v > 3000$ km/s), the prediction error grew exponentially, proving the simulation's high fidelity.

![Newtonian Error Analysis](./relativistic_breakdown_analysis.png)
*Figure 2: Deviation of the Newtonian approximation (Orange line) from the Relativistic Truth (Zero line).*

### Phase 2: The Relativistic Correction
We then updated the Agent's tool to use the inverse Relativistic formula. The Agent successfully orchestrated the new workflow, restoring accuracy to **machine precision** ($Error < 10^{-5}$ km/s).

![Relativistic Fix](./relativistic_fix_verification.png)
*Figure 3: After the fix, the Agent's predictions (Green dots) align perfectly with the simulation.*

## 🛠️ How It Works (The Pipeline)
1.  **Simulation Layer (Python):** Generates 1M spatial coordinates ($x,y,z$) and spectral data.
2.  **Reasoning Layer (Nemotron):** The AI parses unstructured telescope data:
    > *"Telescope pointing at (-46.6, 7.9). Observed Spectral Line: 668.25 nm."*
3.  **Tool Layer (Python):** The AI constructs a precise tool call:
    > `TOOL_CALL: calculate_v_recession(obs_nm=668.25, rest_nm=656.28)`

## 🚀 Key Takeaway
We demonstrated that **Small Language Models (SLMs)** can effectively orchestrate high-precision scientific workflows. By offloading the calculation to deterministic tools, Nemotron-Mini-4B achieved **100% accuracy** on a complex Relativistic Physics task, running entirely on a single **NVIDIA T4 GPU** (Google Colab).

## 🔗 Stack
* **Model:** `nvidia/Nemotron-Mini-4B-Instruct` (4-bit Quantized)
* **Libraries:** `Transformers`, `BitsAndBytes`, `NumPy`, `Pandas`
* **Visualization:** `Matplotlib`, `Seaborn`