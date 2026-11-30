# ◈ QUANTUM-THREAT — Quantum Threat Detection Engine

<p align="center">
  <img src="assets/banner.png" alt="QUANTUM-THREAT Banner" width="100%">
</p>

<p align="center">
  A Quantum-Inspired Cyber Threat Detection Engine for Teleportation-Based Quantum Digital Signature Protocols.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?logo=python" alt="Python">
  <img src="https://img.shields.io/badge/NumPy-Scientific%20Computing-013243?logo=numpy" alt="NumPy">
  <img src="https://img.shields.io/badge/SciPy-Scientific%20Computing-8CAAE6?logo=scipy" alt="SciPy">
  <img src="https://img.shields.io/badge/Matplotlib-Visualization-11557C" alt="Matplotlib">
  <img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
</p>

<p align="center">
  <a href="https://github.com/ISBANDURAHUMAN-R/QUANTUM-THREAT/actions">
    <img src="https://github.com/ISBANDURAHUMAN-R/QUANTUM-THREAT/actions/workflows/ci.yml/badge.svg" alt="CI">
  </a>
</p>

---

## ✴︎ About

QUANTUM-THREAT is a quantum-inspired cyber threat detection framework engineered for teleportation-based Quantum Digital Signature (QDS) protocols.

It identifies threats to digital signature authenticity and integrity without relying on artificial intelligence or machine learning heuristics. Security verification is derived from foundational quantum mechanics, including Pauli error decomposition, Bell-CHSH entanglement witnesses, and statistical threshold bounds.

## ❖ Key Features

- **Multi-Party Quantum Protocol:** Implements a quantum teleportation-based QDS protocol connecting Alice (Signer), Bob (Recipient), and Charlie (Auditor).
- **Non-AI Threat Detection:** Uses Quantum Bit Error Rate (QBER) analysis and Bell-CHSH entanglement correlation witnesses.
- **Statistical Verification:** Applies one-tailed Hoeffding bounds and exact Binomial p-values for threshold testing.
- **Quantum Attack Simulation:** Simulates seven attack vectors: intercept-resend, ancilla probing, MITM, forgery, framing, replay, and channel jamming.
- **Interactive Cyber Command Center:** Provides a web-based dashboard for threat monitoring and simulation results.
- **Command-Line Execution:** Includes a CLI runner for protocol execution and threat analysis.

## ➴ System Architecture

```mermaid
flowchart TD
    subgraph PROTOCOL["Quantum Digital Signature Protocol"]
        A["Alice - Signer"]
        B["Quantum Channel"]
        C["Bob - Recipient"]
        D["Charlie - Auditor"]

        A -->|"Entangled Pairs"| B
        B -->|"Teleported States"| C
        B -->|"Verification"| D
    end

    subgraph ENGINE["Threat Detection Engine"]
        E["Threat Detector"]
        F["Pauli Error Decomposition"]
        G["QBER & Decoy State Analyzer"]
        H["Bell-CHSH Correlator"]
        I["Hoeffding & Binomial Bounds"]

        E --> F
        E --> G
        E --> H
        F --> I
        G --> I
        H --> I
    end

    B -->|"Channel Disturbance"| E

    I --> J{"Signature Verification"}

    J -->|"Authentic"| K["Signature Accepted"]
    J -->|"Eavesdropping Detected"| L["Abort & Alert Command Center"]
```

## ➵ Quick Start

Get the threat detection engine running locally.

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Run the Simulation

```bash
python run_simulation.py
```

### 3. Launch the Interactive CLI

```bash
python cli/main_cli.py
```

### 4. Run the Test Suite

```bash
python run_tests.py
```

## ⬢ Technologies Used

- Python 3.10+
- NumPy
- SciPy
- Matplotlib
- HTML5
- CSS3
- JavaScript (Vanilla)

## ⟡ Requirements

- Python 3.10 or higher
- pip
- Dependencies listed in `requirements.txt`

## ▲ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/ISBANDURAHUMAN-R/QUANTUM-THREAT.git
```

### 2. Navigate to the Project

```bash
cd QUANTUM-THREAT
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Execute the Test Suite

```bash
python run_tests.py
```

### 5. Launch the Interactive CLI

```bash
python cli/main_cli.py
```

### 6. Launch the Simulation and Web Dashboard

```bash
python run_simulation.py
```

## ※ Developer

**Created, Developed & Owned by Isbandu Rahuman R**

GitHub: [ISBANDURAHUMAN-R](https://github.com/ISBANDURAHUMAN-R)


QUANTUM-THREAT is a quantum-inspired security research project focused on detecting threats to quantum digital signature protocols using mathematical and statistical verification.
