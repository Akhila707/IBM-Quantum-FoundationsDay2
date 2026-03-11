# IBM Quantum Foundations

<div align="center">

![IBM Quantum](https://img.shields.io/badge/IBM%20Quantum-052FAD?style=flat-square&logo=ibm&logoColor=white)
![Qiskit](https://img.shields.io/badge/Qiskit-6929C4?style=flat-square&logoColor=white)
![Python 3.10](https://img.shields.io/badge/Python%203.10-1a1a2e?style=flat-square&logo=python&logoColor=4fc3f7)
![Jupyter](https://img.shields.io/badge/Jupyter-1a1a2e?style=flat-square&logo=jupyter&logoColor=4fc3f7)
![Day 2](https://img.shields.io/badge/Day%2002-Complete-4fc3f7?style=flat-square)
![Day 3](https://img.shields.io/badge/Day%2003-Loading...-555555?style=flat-square)

</div>

<br/>

```
  ╔═══════════════════════════════════════════════════════╗
  ║   |ψ⟩ = α|0⟩ + β|1⟩     where |α|² + |β|² = 1      ║
  ║   |Φ+⟩ = (1/√2)(|00⟩ + |11⟩)     Bell State         ║
  ╚═══════════════════════════════════════════════════════╝
```

<div align="center">
<i>Part of the IBM Quantum 20-Day Learning Sprint · VIT Chennai</i>
</div>

---

## Overview

Three Jupyter notebooks covering the foundational concepts of quantum computing — superposition, entanglement, and multi-gate circuit construction — implemented and simulated using IBM's Qiskit framework.

| Notebook | Concept | Gate(s) | Simulator |
|----------|---------|---------|-----------|
| `01_superposition.ipynb` | Quantum Superposition | H | AerSimulator |
| `02_entanglement.ipynb` | Quantum Entanglement | H + CNOT | AerSimulator |
| `03_quantum_circuits.ipynb` | Multi-Gate Circuits | X + H + CX + CCX | AerSimulator |

---

## Notebooks

### 01 · Superposition

```
|ψ⟩ = α|0⟩ + β|1⟩
```

Applies the **Hadamard gate** to a single qubit, demonstrating equal probability collapse across 1000 measurement shots.

```
q: ─[ H ]─[ M ]─
c: 1/═══════════
```

```
Results (1000 shots):
  |0⟩  ██████████████████████  499  (49.9%)
  |1⟩  ███████████████████████ 501  (50.1%)
```

---

### 02 · Entanglement

```
|Φ+⟩ = (1/√2)(|00⟩ + |11⟩)
```

Constructs a **Bell State** using H + CNOT. Once entangled, measuring qubit 0 instantly determines qubit 1 — regardless of distance.

```
q_0: ─[ H ]──■──[ M ]─
             │
q_1: ────────X──[ M ]─
```

```
Results (1000 shots):
  |00⟩  ██████████████████████  505  (50.5%)
  |11⟩  █████████████████████   495  (49.5%)
  |01⟩                            0  ← never occurs
  |10⟩                            0  ← never occurs
```

> The absence of `|01⟩` and `|10⟩` is the direct experimental signature of entanglement.

---

### 03 · Multi-Gate Circuit

```
3 qubits → X → H → CNOT → Toffoli → Measure
```

Chains four gate types across three qubits. The Toffoli (CCX) gate acts as a quantum AND — only flips the target qubit when both controls are `|1⟩`.

```
q_0: ─[ X ]────────■───[ M ]─
q_1: ───────[ H ]──■───[ M ]─
q_2: ──────────────X───[ M ]─
```

```
Results (1000 shots):
  |011⟩  █████████████████████   495  (49.5%)
  |001⟩  ██████████████████████  505  (50.5%)
  — only 2 of 8 possible states observed
```

---

## Tech Stack

```python
qiskit          >= 1.0.0    # quantum circuit construction
qiskit-aer      >= 0.17.2   # local statevector simulation
matplotlib      >= 3.7.0    # measurement visualisation
python-dotenv   >= 1.0.0    # credential isolation
jupyter         >= 7.0.0    # notebook environment
```

---

## Setup

```bash
# clone
git clone https://github.com/Akhila707/IBM-Quantum-FoundationsDay2.git
cd IBM-Quantum-FoundationsDay2

# install
pip install -r requirements.txt

# configure IBM token (optional — only needed for real hardware)
echo IBM_QUANTUM_TOKEN=your_token_here > .env

# launch
jupyter notebook
```

> The `.env` file is listed in `.gitignore` and will never be committed.

---

## Project Structure

```
IBM-Quantum-FoundationsDay2/
│
├── notebooks/
│   ├── 01_superposition.ipynb
│   ├── 02_entanglement.ipynb
│   └── 03_quantum_circuits.ipynb
│
├── results/
│   ├── superposition_results.png
│   ├── entanglement_results.png
│   └── quantum_circuits_results.png
│
├── .env                ← credentials  (not committed)
├── .gitignore
├── requirements.txt
└── README.md
```

---

## Concepts Reference

| Concept | Description | Gate |
|---------|-------------|------|
| Superposition | Qubit holds probability amplitudes for both states until measured | H |
| Entanglement | Composite system whose state cannot be described independently | CX |
| Phase kickback | Control qubit acquires phase from target during gate operation | — |
| Toffoli gate | Reversible classical AND; universal for quantum computation | CCX |
| Bell state | Maximally entangled two-qubit state; basis for quantum protocols | H + CX |

---

## Sprint Progress

```
Day 01  ──  ✅  Qiskit setup · Hello Quantum · first IBM cloud circuit
Day 02  ──  ✅  Superposition · Entanglement · Multi-gate circuits
Day 03  ──  ⬡   Quantum gates deep-dive: X, H, CNOT, Toffoli · Grover's intuition
Day 04  ──  ·   Variational Algorithm Design · VQE basics · parametric circuits
Day 05  ──  ·   QAOA intro · optimisation landscape · Qiskit Patterns
Day 06  ──  ·   Quantum Error Mitigation · noise models · ZNE
Day 07  ──  ·   Review · run all experiments on real IBM hardware
·
·
Day 20  ──  ·   Final push · 50+ applications · LinkedIn article
```

---

## Security

- Credentials stored in `.env`, excluded from version control via `.gitignore`
- Token preview limited to first 8 characters in notebook output
- All notebooks in this repo run fully on local AerSimulator — no token required

---

<div align="center">

[![GitHub](https://img.shields.io/badge/Akhila707-181717?style=flat-square&logo=github)](https://github.com/Akhila707)
&nbsp;·&nbsp;
[![IBM Quantum](https://img.shields.io/badge/IBM%20Quantum-052FAD?style=flat-square&logo=ibm&logoColor=white)](https://quantum.ibm.com)

</div>
