## About the Project

<p align="center">

<a href="https://github.com/ISBANDURAHUMAN-R/QUANTUM-THREAT/actions"><img src="https://github.com/ISBANDURAHUMAN-R/QUANTUM-THREAT/actions/workflows/ci.yml/badge.svg" alt="CI"></a>   <img src="https://img.shields.io/badge/Python-3.10%2B-blue.svg" alt="Python 3.10+">   <img src="https://img.shields.io/badge/Physics-QDS%20%26%20Bell--CHSH-purple.svg" alt="QDS & Bell-CHSH">   <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT"></a>

✴︎ About

*Provide a concise project description.*

▣ Project Structure

```text
```text
QUANTUM-THREAT/
├── .github/
│   └── workflows/
├── assets/
│   └── banner.png
├── benchmark_results/
│   ├── attack_detection_radar.png
│   ├── benchmark_summary.json
│   └── security_scaling_curves.png
├── blockchain/
│   ├── qds_oracle_bridge.py
│   └── quantum_signature_verifier.sol
├── cli/
│   └── main_cli.py
├── core/
│   ├── bell_pairs.py
│   ├── qds_protocol.py
│   ├── quantum_states.py
│   └── teleportation.py
├── docs/
│   ├── delivery_table.md
│   └── mathematical_formulation.md
├── simulation/
│   ├── attack_simulator.py
│   ├── benchmark_engine.py
│   └── noise_channels.py
├── tests/
│   ├── test_qds_protocol.py
│   ├── test_quantum_core.py
│   ├── test_statistical_bounds.py
│   └── test_threat_detection.py
├── threat_detection/
│   ├── anti_replay_engine.py
│   ├── decoy_state_analyzer.py
│   ├── quantum_metrics.py
│   ├── statistical_bounds.py
│   └── threat_detector.py
├── ui/
│   ├── static/
│   └── dashboard_app.py
├── LICENSE
├── README.md
├── demo.py
├── requirements.txt
├── run_simulation.py
└── run_tests.py
```
```

❖ Key Features

- **Multi-Party QDS Protocol**: Implements quantum teleportation-based digital signatures connecting Alice (Signer), Bob (Recipient), and Charlie (Auditor).
- **Non-AI Quantum Threat Detection**: Uses Quantum Bit Error Rate (QBER) analysis, decoy-state checks, anti-replay engines, and Bell-CHSH entanglement correlation witnesses.
- **Statistical Security Bounds**: Enforces one-tailed Hoeffding bounds and exact Binomial p-value threshold testing.
- **7-Vector Attack Simulation Engine**: Simulates intercept-resend, ancilla probing, MITM, forgery, framing, replay, and channel jamming attacks.
- **Blockchain Oracle Bridge**: Includes a Solidity signature verifier (`quantum_signature_verifier.sol`) and Python oracle bridge (`qds_oracle_bridge.py`).
- **Cyber Command Center & CLI**: Interactive web dashboard (`ui/dashboard_app.py`), CLI runner (`cli/main_cli.py`), and benchmark plotting.

➵ Quick Start



⬢ Technologies Used

- **Core Language**: Python 3.10+
- **Scientific Computing**: NumPy, SciPy
- **Visualization**: Matplotlib
- **Web Dashboard**: HTML5, CSS3, Vanilla JavaScript
- **Smart Contract Bridge**: Solidity (`blockchain/quantum_signature_verifier.sol`)

➴ System Architecture

```mermaid
flowchart TD
    subgraph Protocol ["QDS Protocol"]
        Alice["Alice (Signer)"] -->|"Entangled Pairs"| Channel["Quantum Channel"]
        Channel -->|"Teleported States"| Bob["Bob (Recipient)"]
        Channel -->|"Verification"| Charlie["Charlie (Auditor)"]
    end

    subgraph Engine ["Threat Detection"]
        Channel -->|"Disturbance"| Detector["Threat Detector"]
        Detector -->|"Pauli Errors"| QBER["QBER and\nDecoy<br/>State\nAnalyzer"]
        Detector -->|"Entanglement"| CHSH["Bell-CHSH<br/>Correla\ntor"]
        QBER --> Bound["Hoeffding\nand<br/>Binomial\nBounds"]
        CHSH --> Bound
    end

    Bound -->|"Tamper-Proof"| Verdict{"Signature<br/>Verification"}
    Verdict -->|"Authentic"| Accept["Signature<br/>Accepte\nd"]
    Verdict -->|"Eavesdropping"| Reject["Abort and\nAlert<br/>Command\nCenter"]
```

```mermaid
flowchart LR
    Init["Generate Bell\nPairs<br/>and Quantum\nStates"] --> Sign["Alice Signs\nvia<br/>Quantum\nTeleportation"]
    Sign --> Channel["Transmit\nOver<br/>Noisy/Attacke\nd Channel"]
    Channel --> Analyze["Compute QBER,\nDecoy<br/>and CHSH\nMetrics"]
    Analyze --> Bounds["Test Hoeffding\nand<br/>Binomial\nThresholds"]
    Bounds --> Decide["Accept Signature\nor<br/>Trigger Threat\nAlert"]
```

⟡ Requirements

- Python 3.10 or higher

▲ Installation



※ Developer

**Isbandu Rahuman R.**

## About The Project

**QUANTUM-THREAT** is a quantum-inspired cyber threat detection framework engineered for teleportation-based Quantum Digital Signature (QDS) protocols. It identifies threats to digital signature authenticity and integrity without relying on AI or machine learning heuristics. Security verification is derived strictly from foundational quantum mechanics, including Pauli error decomposition, Bell-CHSH entanglement witnesses, decoy-state analysis, and rigorous statistical threshold bounds.

## System Architecture

```mermaid
flowchart TD
    subgraph Protocol ["QDS Protocol"]
        Alice["Alice (Signer)"] -->|"Entangled Pairs"| Channel["Quantum Channel"]
        Channel -->|"Teleported States"| Bob["Bob (Recipient)"]
        Channel -->|"Verification"| Charlie["Charlie (Auditor)"]
    end

    subgraph Engine ["Threat Detection"]
        Channel -->|"Disturbance"| Detector["Threat Detector"]
        Detector -->|"Pauli Errors"| QBER["QBER and Decoy<br/>State Analyzer"]
        Detector -->|"Entanglement"| CHSH["Bell-CHSH<br/>Correlator"]
        QBER --> Bound["Hoeffding and<br/>Binomial Bounds"]
        CHSH --> Bound
    end

    Bound -->|"Tamper-Proof"| Verdict{"Signature<br/>Verification"}
    Verdict -->|"Authentic"| Accept["Signature<br/>Accepted"]
    Verdict -->|"Eavesdropping"| Reject["Abort and Alert<br/>Command Center"]
```

## Workflow / Execution Flow

```mermaid
flowchart LR
    Init["Generate Bell Pairs<br/>and Quantum States"] --> Sign["Alice Signs via<br/>Quantum Teleportation"]
    Sign --> Channel["Transmit Over<br/>Noisy/Attacked Channel"]
    Channel --> Analyze["Compute QBER, Decoy<br/>and CHSH Metrics"]
    Analyze --> Bounds["Test Hoeffding and<br/>Binomial Thresholds"]
    Bounds --> Decide["Accept Signature or<br/>Trigger Threat Alert"]
```

## Setup

```bash
git clone https://github.com/ISBANDURAHUMAN-R/QUANTUM-THREAT.git
cd QUANTUM-THREAT
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Usage

```bash

## Run Quick Demonstration

python demo.py

## Launch Interactive Cli

python cli/main_cli.py

## Run Simulation Benchmark And Web Dashboard

python run_simulation.py
```

## Testing

Execute the automated test suite covering quantum core, QDS protocol, statistical bounds, and threat detection:
```bash
python run_tests.py
```

## Future Improvements

- Hardware-in-the-loop Qiskit / PennyLane quantum backend adapters.
- Post-quantum classical authentication channel integration (CRYSTALS-Dilithium).
- Extended multi-hop quantum repeater noise modeling.

## Contribution

Contributions are welcome. Please fork the repository, create a feature branch, verify `python run_tests.py` passes, and open a pull request.

## License

This project is licensed under the [MIT License](LICENSE).

## Developer / Credits

Developer: Isbandu Rahuman R.  
GitHub: [ISBANDURAHUMAN-R](https://github.com/ISBANDURAHUMAN-R)

