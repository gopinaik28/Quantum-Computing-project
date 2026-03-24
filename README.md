# Grover's Algorithm Implementation in Qiskit

This project implements **Grover's Search Algorithm** using the Qiskit SDK to demonstrate quantum amplitude amplification. The goal is to locate two specific marked states within a 10-qubit search space ($N = 2^{10} = 1024$ possible states).

## 🎯 Objectives
* **Superposition:** Initialize a 10-qubit register into an equal superposition of all computational basis states.
* **Manual Oracle:** Construct a phase-flip oracle specifically for the target bitstrings: `0110011010` and `1101010001`.
* **Diffusion Operator:** Implement the "Inversion about the Mean" operator to amplify the probability amplitudes of the marked states.
* **Iteration Analysis:** Observe the progression of the algorithm through 1, 3, 5, and 10 iterations.

## 🛠️ Implementation Details
The circuit is built manually using fundamental quantum gates ($H$, $X$, and $MCX$) to strictly follow assignment requirements and avoid high-level black-box functions.

### Circuit Structure


The circuit consists of:
1. **Hadamard Transform:** To create the initial state $|\psi\rangle$.
2. **Oracle ($U_\omega$):** Flips the phase of the target states.
3. **Diffuser ($U_s$):** Performs the reflection about the average amplitude.

## 📊 Results
The following histograms show the probability distribution across the search space. As the number of Grover iterations increases, the probability of measuring the two marked states increases significantly.

### 10 Iterations (Optimal Amplification)


By 10 iterations, the two target states stand out clearly against the background noise of the other 1022 states, providing a high-confidence measurement.

## 🚀 How to Run
1. **Prerequisites:**
   Ensure you have Python 3.10+ and the required libraries installed:
   ```bash
   pip install qiskit qiskit-aer matplotlib pylatexenc
