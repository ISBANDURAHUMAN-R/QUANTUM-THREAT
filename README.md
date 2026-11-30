## About the Project

<p align="center">

<a href="https://github.com/ISBANDURAHUMAN-R/QUANTUM-THREAT/actions"><img src="https://github.com/ISBANDURAHUMAN-R/QUANTUM-THREAT/actions/workflows/ci.yml/badge.svg" alt="CI"></a>   <img src="https://img.shields.io/badge/Python-3.10%2B-blue.svg" alt="Python 3.10+">   <img src="https://img.shields.io/badge/Physics-QDS%20%26%20Bell--CHSH-purple.svg" alt="QDS & Bell-CHSH">   <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT"></a>

✴︎ About

*Provide a concise project description.*

▣ Project Structure

```text
*No explicit structure section.*
```

❖ Key Features

*List features here.*

➵ Quick Start

*Fast start instructions.*

⬢ Technologies Used

*List tech.*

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
        Detector -->|"Pauli Errors"| QBER["QBER\nand\nDecoy<br/>State\n\nAnalyzer"]
        Detector -->|"Entanglement"| CHSH["Bell-CHSH<br/>Correla\n\ntor"]
        QBER --> Bound["Hoeffding\nand<br/>Bi\nnomial\nBounds"]
        CHSH --> Bound
    end

    Bound -->|"Tamper-Proof"| Verdict{"Signature<br/>Verification"}
    Verdict -->|"Authentic"| Accept["Signature<br/>Accepte\n\nd"]
    Verdict -->|"Eavesdropping"| Reject["Abort\nand\nAlert<br/>Command\n\nCenter"]
```

```mermaid
flowchart LR
    Init["Generate\nBell\nPairs<br/>and\nQuantum\nStates"] --> Sign["Alice\nSigns\nvia<br/>Quantum\n\nTeleportation"]
    Sign --> Channel["Transmit\nOver<br/>No\nisy/Attacke\nd\nChannel"]
    Channel --> Analyze["Compute\nQBER,\nDecoy<br/>and\nCHSH\nMetrics"]
    Analyze --> Bounds["Test\nHoeffding\nand<br/>Bin\nomial\nThresholds"]
    Bounds --> Decide["Accept\nSignature\nor<br/>Trig\nger Threat\nAlert"]
```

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

*Specify requirements.*

▲ Installation

*Installation steps.*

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

