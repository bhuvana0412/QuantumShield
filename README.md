# QuantumShield

**BB84 Quantum Key Distribution and Eavesdropper Detection Simulator**

QuantumShield is an educational quantum cryptography simulation built using Python, Qiskit, and Gradio. It demonstrates the BB84 Quantum Key Distribution (QKD) protocol and illustrates how an eavesdropper can be detected by analysing the Quantum Bit Error Rate (QBER).

## Project Overview

QuantumShield simulates secure key exchange between two users, Alice and Bob, in the presence of a potential eavesdropper, Eve.

- **Alice:** Prepares and sends randomly encoded quantum bits (qubits).
- **Bob:** Measures the received qubits using randomly selected measurement bases.
- **Eve:** Represents an unauthorized third party who attempts to intercept the communication.

The simulation demonstrates how intercept-resend attacks can introduce detectable errors into the shared key.

## Features

- BB84 quantum state preparation and measurement.
- Random basis selection and basis sifting.
- Intercept-resend eavesdropper simulation.
- Adjustable eavesdropping probability.
- QBER estimation using a 25% sample.
- Illustrative 11% QBER reference threshold.
- Qubit journey table for examining transmission and measurement results.
- Interactive charts and simulation results.
- One-time XOR-based message demonstration.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Qiskit | Quantum circuit simulation |
| Qiskit Aer | Quantum circuit execution on a simulator |
| Gradio | Interactive web dashboard |
| Plotly | Interactive visualizations |
| Matplotlib | Data visualization |
| Pandas | Data handling and result presentation |
| Google Colab | Development and execution environment |

## How to Run

1. Open `Quantum_Shield.ipynb` in Google Colab.
2. Select **Runtime → Run all**.
3. Allow the notebook to install the required packages.
4. Wait for the Gradio dashboard to launch.
5. Interact with the dashboard to configure and run BB84 simulations.
6. Stop the running cell to terminate the dashboard.

**Note:** Simulation results vary between runs because quantum bits and measurement bases are randomly generated.

## Understanding QBER

Quantum Bit Error Rate (QBER) measures the proportion of differing bits between Alice's and Bob's sifted keys in the selected comparison sample.

When Eve intercepts and resends quantum states using randomly selected bases, errors may be introduced into the communication.

QuantumShield estimates QBER using a 25% sample of the sifted key and displays an illustrative 11% reference value to demonstrate potential eavesdropping detection.

The 11% value is an educational reference, not a universal security guarantee. Actual security thresholds depend on the protocol implementation, assumptions and security analysis.

## Project Architecture

1. **State Preparation:** Alice generates random bits and encoding bases and prepares corresponding quantum states.
2. **Transmission:** The prepared states are passed through the simulated quantum channel.
3. **Eavesdropping:** Eve can optionally intercept and resend quantum states based on the selected interception probability.
4. **Measurement:** Bob measures the received states using randomly selected bases.
5. **Basis Sifting:** Alice and Bob compare their bases and retain the matching positions.
6. **Error Estimation:** A sample of the sifted bits is compared to estimate QBER.
7. **Result Analysis:** The dashboard presents the simulation results and indicates whether the observed error rate raises an eavesdropping concern.

## Limitations

- The project uses a quantum simulator rather than physical quantum hardware.
- Channel noise is not modelled.
- Error correction and privacy amplification are not implemented.
- Authentication is not implemented.
- Partial interception may produce an error rate below the illustrative 11% reference.
- The XOR message demonstration is an educational example, not production-grade encryption or a complete secure communication system.
- The simulation demonstrates fundamental BB84 concepts and should not be treated as a deployable cryptographic solution.

## Project Structure

```text
QuantumShield-BB84/
│
├── README.md
└── Quantum_Shield.ipynb
```

## Acknowledgements

- 1M1B Quantum Computing Virtual Internship – Projects Handbook (Project 14).
- Qiskit and Qiskit Aer.
- Gradio, Plotly, Matplotlib and Pandas.
- ChatGPT – assistance with development and debugging.
- Claude – assistance with code review and documentation.

## Author

**Bhuvana Pradishna D**  
B.E. Computer Science and Design  
Easwari Engineering College, Chennai, Tamil Nadu, India.

---

*QuantumShield is an educational project developed as part of the 1M1B Quantum Computing Virtual Internship.*
