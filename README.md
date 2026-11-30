<p align="center">
  <img src="assets/banner.png" alt="QUANTUM-THREAT Banner" width="100%">
</p>

# ◈ Quantum Threat Detection Engine

[![CI](https://github.com/ISBANDURAHUMAN-R/QUANTUM-THREAT/actions/workflows/ci.yml/badge.svg)](https://github.com/ISBANDURAHUMAN-R/QUANTUM-THREAT/actions)

## ◆ About the Project
This framework provides a quantum-inspired cyber threat detection engine engineered for teleportation-based Quantum Digital Signature (QDS) protocols. It identifies threats to digital signature authenticity and integrity without relying on artificial intelligence or machine learning heuristics. Security verification is derived strictly from foundational quantum mechanics, including Pauli error decomposition, Bell-CHSH entanglement witnesses, and rigorous statistical threshold bounds.

```mermaid
flowchart TD
    subgraph Protocol ["&nbsp; Quantum Digital Signature Protocol &nbsp;"]
        Alice["&nbsp; Alice (Signer) &nbsp;"] -->|"&nbsp; Entangled Pairs &nbsp;"| Channel["&nbsp; Quantum Channel &nbsp;"]
        Channel -->|"&nbsp; Teleported States &nbsp;"| Bob["&nbsp; Bob (Recipient) &nbsp;"]
        Channel -->|"&nbsp; Verification &nbsp;"| Charlie["&nbsp; Charlie (Auditor) &nbsp;"]
    end
    subgraph Engine ["&nbsp; Threat Detection Engine &nbsp;"]
        Channel -->|"&nbsp; Disturbance &nbsp;"| Detector["&nbsp; Threat Detector &nbsp;"]
        Detector -->|"&nbsp; Pauli Error &nbsp;<br/>&nbsp; Decomposition &nbsp;"| QBER["&nbsp; QBER &amp; Decoy &nbsp;<br/>&nbsp; State Analyzer &nbsp;"]
        Detector -->|"&nbsp; Entanglement &nbsp;"| CHSH["&nbsp; Bell-CHSH &nbsp;<br/>&nbsp; Correlator &nbsp;"]
        QBER --> Bound["&nbsp; Hoeffding &amp; &nbsp;<br/>&nbsp; Binomial Bounds &nbsp;"]
        CHSH --> Bound
    end
    Bound -->|"&nbsp; Tamper-Proof &nbsp;"| Verdict{"&nbsp; Signature &nbsp;<br/>&nbsp; Verification &nbsp;"}
    Verdict -->|"&nbsp; Authentic &nbsp;"| Accept["&nbsp; Signature &nbsp;<br/>&nbsp; Accepted &nbsp;"]
    Verdict -->|"&nbsp; Eavesdropping &nbsp;"| Reject["&nbsp; Abort &amp; Alert &nbsp;<br/>&nbsp; Command Center &nbsp;"]
```

## ❖ Key Features
- Multi-party quantum teleportation QDS protocol implementation connecting Alice (Signer), Bob (Recipient), and Charlie (Auditor).
- Non-AI threat detection utilizing Quantum Bit Error Rate (QBER) analysis and Bell-CHSH entanglement correlation witnesses.
- Rigorous statistical threshold testing using one-tailed Hoeffding bounds and exact Binomial p-values.
- Simulation engine for 7 quantum cyber attack vectors: intercept-resend, ancilla probing, MITM, forgery, framing, replay, and channel jamming.
- Interactive web-based cyber command center dashboard and command-line execution runner.

## ⬢ Technologies Used
- Python 3.10+
- NumPy
- SciPy
- Matplotlib
- HTML5 & CSS3
- JavaScript (Vanilla)

## § Requirements
- Python 3.10 or higher

## ▲ Installation & Execution
```bash
# Install dependencies
pip install -r requirements.txt

# Execute test suite
python run_tests.py

# Launch interactive CLI
python cli/main_cli.py

# Launch simulation benchmark and web dashboard
python run_simulation.py
```

## ※ Developer
Developer: ISBANDU RAHUMAN R  
GitHub: https://github.com/ISBANDURAHUMAN-R
