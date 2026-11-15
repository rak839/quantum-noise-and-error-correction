# Experimental Findings — Quantum Noise and Error Correction

## Experiment 1 — Qubit Basics and Superposition

**Objective:** To understand qubit initialization, superposition and measurement.

**Method:** A single qubit was initialized in the |0⟩ state. A Hadamard gate was applied to create an equal superposition, followed by measurement over 1,000 shots. A second circuit measured the initial state without applying the Hadamard gate.

**Observed results:**
- With the Hadamard gate: 506 measurements of 0 and 494 measurements of 1.
- Without the Hadamard gate: 1,000 measurements of 0.

**Finding:** The Hadamard gate created an approximately equal measurement distribution. The initial |0⟩ state produced 0 in every measurement when no gate was applied.

---

## Experiment 2 — Bit-Flip Noise

**Objective:** To investigate how increasing bit-flip probability affects measurement error.

**Method:** Independent bit-flip noise was introduced into a single-qubit circuit. The probability was varied from 0 to 0.5, with 5,000 measurement shots per probability.

**Observed results:**

| Noise probability | Observed error rate |
|---:|---:|
| 0.00 | 0.0000 |
| 0.05 | 0.0504 |
| 0.10 | 0.0970 |
| 0.20 | 0.2060 |
| 0.30 | 0.3040 |
| 0.40 | 0.3954 |
| 0.50 | 0.5054 |

**Finding:** The observed error rate increased approximately linearly with the bit-flip probability and closely followed the expected probability. Small deviations were caused by finite measurement shots.

---

## Experiment 3 — Phase-Flip Noise

**Objective:** To investigate the effect of phase-flip errors on a qubit prepared in superposition.

**Method:** A Hadamard gate prepared the qubit in the |+⟩ state. Phase-flip noise was introduced before a second Hadamard gate and measurement.

**Observed results:**

| Noise probability | Observed error rate |
|---:|---:|
| 0.00 | 0.0000 |
| 0.05 | 0.0546 |
| 0.10 | 0.0986 |
| 0.20 | 0.2014 |
| 0.30 | 0.3058 |
| 0.40 | 0.4018 |
| 0.50 | 0.5034 |

**Finding:** The measured error rate increased with phase-flip probability. Although a phase flip does not directly change computational-basis measurement probabilities for every state, its effect became visible after the second Hadamard gate.

---

## Experiment 4 — Quantum Fidelity Analysis

**Objective:** To study how bit-flip and phase-flip noise affect quantum-state fidelity.

**Method:** Density matrices were used to calculate fidelity under different noise probabilities. The experiment compared:
- Bit-flip noise acting on |0⟩.
- Phase-flip noise acting on |+⟩.

**Theoretical result:**

For both selected states and their corresponding noise channels:

F = 1 − p

**Observed behaviour from the calculated fidelity curves:**
- Fidelity began at 1 when noise probability was zero.
- Fidelity decreased linearly as noise probability increased.
- At a noise probability of 0.5, fidelity was 0.5.
- At a noise probability of 1, fidelity reached 0.

**Finding:** Both selected state and noise-channel combinations produced the same fidelity relationship. When the error occurs, the resulting state is orthogonal to the original state.

**Note:** These are analytical density-matrix calculations, not estimates from measurement shots.

---

## Experiment 5 — Three-Qubit Quantum Error Correction

**Objective:** To implement a three-qubit repetition code that corrects single bit-flip errors.

**Method:** A logical |0⟩ state was encoded using three physical qubits. Two ancilla qubits extracted error syndromes, which were used to identify and correct a single bit-flip error. The logical qubit was subsequently decoded and measured.

**Observed result at p = 0.1:**
- Total measurement shots: 5,000
- Correct output (0): 4,861
- Incorrect output (1): 139
- Observed logical error rate: 2.78%

**Finding:** The three-qubit repetition code reduced the impact of independent bit-flip errors in this simulation.

**Limitations:**
- It corrects bit-flip errors, not arbitrary quantum errors.
- Encoding, syndrome extraction and correction gates were treated as ideal.
- The experiment used a simulator rather than physical quantum hardware.

---

## Experiment 6 — Comparison of Corrected and Uncorrected Error Rates

**Objective:** To evaluate the effectiveness of three-qubit error correction under independent bit-flip noise.

**Method:** A single unprotected qubit was compared with a three-qubit repetition code. Noise probabilities ranged from 0 to 0.5, using 5,000 shots per probability.

**Theoretical logical error probability:**

P(logical error) = 3p²(1 − p) + p³

**Observed results:**

| Physical noise | Uncorrected error | Corrected error | Theoretical error |
|---:|---:|---:|---:|
| 0.00 | 0.0000 | 0.0000 | 0.00000 |
| 0.05 | 0.0490 | 0.0084 | 0.00725 |
| 0.10 | 0.1030 | 0.0262 | 0.02800 |
| 0.15 | 0.1572 | 0.0620 | 0.06075 |
| 0.20 | 0.2014 | 0.1082 | 0.10400 |
| 0.25 | 0.2504 | 0.1538 | 0.15625 |
| 0.30 | 0.2962 | 0.2146 | 0.21600 |
| 0.35 | 0.3688 | 0.2760 | 0.28175 |
| 0.40 | 0.4054 | 0.3480 | 0.35200 |
| 0.45 | 0.4470 | 0.4344 | 0.42525 |
| 0.50 | 0.4950 | 0.5170 | 0.50000 |

**Observations:**
1. The uncorrected error rate increased approximately linearly with physical noise probability.
2. The corrected logical error rate was lower than the uncorrected error rate at low and moderate noise probabilities.
3. The simulated corrected error rate generally followed the theoretical prediction.
4. At a physical noise probability of 0.5, the correction advantage disappeared. The small difference between simulation and theory is consistent with finite-shot variation.

**Conclusion:** The simulation demonstrates that three-qubit repetition coding can reduce logical bit-flip errors when physical error probabilities are sufficiently low.

**Limitations:**
- Only independent bit-flip noise was considered.
- Gate and measurement errors were not included in the correction process.
- The results were obtained using a simulator, not physical quantum hardware.
- Finite measurement shots introduce statistical variation.

---

## Overall Project Findings

The experiments demonstrate the effects of bit-flip and phase-flip noise on quantum measurements and state fidelity. The three-qubit repetition code reduced logical bit-flip errors under the simulated conditions.

The results support further investigation into the performance of quantum error correction when errors also affect the gates and measurements used during the correction process.
