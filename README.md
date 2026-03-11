# ⚛️ IBM Quantum Foundations — Day 2

<div align="center">

![Quantum](https://img.shields.io/badge/IBM%20Quantum-Trial-052FAD?style=for-the-badge&logo=ibm&logoColor=white)
![Qiskit](https://img.shields.io/badge/Qiskit-1.0+-6929C4?style=for-the-badge&logo=qiskit&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10-FFD43B?style=for-the-badge&logo=python&logoColor=blue)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Day%202-✅%20Complete-00C853?style=for-the-badge)

</div>

---

<div align="center">

### 🚀 IBM Quantum 20-Day Career Sprint
**MS Data Science | VIT Chennai | April 2025**

*"Running real quantum circuits on IBM hardware — Day by Day"*

</div>

---

## 🌟 What's Inside

> **3 Jupyter notebooks** exploring the fundamental building blocks of quantum computing — built, tested, and simulated using IBM's Qiskit framework.

| # | Notebook | Concept | Key Gate | Result |
|---|----------|---------|----------|--------|
| 01 | `01_superposition.ipynb` | Quantum Superposition | Hadamard (H) | ~50/50 split ✅ |
| 02 | `02_entanglement.ipynb` | Quantum Entanglement | CNOT (CX) | Only \|00⟩ & \|11⟩ ✅ |
| 03 | `03_quantum_circuits.ipynb` | Multi-Gate Circuits | X + H + CX + CCX | Controlled states ✅ |

---

## 🔬 Notebook Highlights

### 📓 Notebook 1 — Superposition
```
|ψ⟩ = α|0⟩ + β|1⟩   where |α|² + |β|² = 1
```
- Applied **Hadamard gate** to put qubit in superposition
- Ran **1000 shots** on AerSimulator
- Result: `|0⟩: 499` and `|1⟩: 501` — perfect 50/50! 🎯

```
     ┌───┐┌─┐
  q: ┤ H ├┤M├
     └───┘└─┘
```

---

### 📓 Notebook 2 — Entanglement
```
|Φ+⟩ = (1/√2)(|00⟩ + |11⟩)
```
- Created **Bell State** using H + CNOT gates
- Einstein's *"spooky action at a distance"* — proven! 👻
- Result: Only `|00⟩` and `|11⟩` — NEVER `|01⟩` or `|10⟩`!

```
     ┌───┐          
q_0: ┤ H ├──■──┤M├
     └───┘┌─┴─┐└─┘
q_1: ─────┤ X ├┤M├
          └───┘└─┘
```

---

### 📓 Notebook 3 — Multi-Gate Quantum Circuit
```
3 Qubits → X + H + CNOT + Toffoli → Measure
```
- Built a **4-gate circuit** with 3 qubits
- Applied: **X → H → CNOT → Toffoli (CCX)**
- Result: Only 2 unique states from 8 possible — gates control outcomes!

```
     ┌───┐               
q_0: ┤ X ├──────■────┤M├
     └───┘┌───┐ │         
q_1: ─────┤ H ├──■──┤M├
          └───┘┌─┴─┐└─┘
q_2: ──────────┤ X ├┤M├
               └───┘└─┘
```

---

## 📊 Results Summary

```
Notebook 1 — Superposition (1000 shots):
  |0⟩ ████████████████████  499 (49.9%)
  |1⟩ █████████████████████ 501 (50.1%)

Notebook 2 — Entanglement (1000 shots):
  |00⟩ ████████████████████  505 (50.5%)
  |11⟩ ████████████████████  495 (49.5%)
  |01⟩                         0 (0.0%) ← Never!
  |10⟩                         0 (0.0%) ← Never!

Notebook 3 — Multi-Gate Circuit (1000 shots):
  |011⟩ ████████████████████  495 (49.5%)
  |001⟩ █████████████████████ 505 (50.5%)
```

---

## 🛠️ Tech Stack

```python
qiskit          >= 1.0.0    # Quantum circuits & gates
qiskit-aer      >= 0.17.2   # Local quantum simulator
matplotlib      >= 3.7.0    # Visualization & plots
python-dotenv   >= 1.0.0    # Secure API key management
jupyter         >= 7.0.0    # Interactive notebooks
```

---

## 🚀 Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/Akhila707/IBM-Quantum-FoundationsDay2.git
cd IBM-Quantum-FoundationsDay2
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Set up API key (optional — for real IBM hardware)
```bash
# Create .env file
echo IBM_QUANTUM_TOKEN=your_token_here > .env
```
> ⚠️ Never commit your `.env` file — it's protected by `.gitignore`!

### 4. Run notebooks
```bash
jupyter notebook
```
Open any notebook from the `notebooks/` folder and run all cells! ▶️

---

## 📁 Project Structure

```
IBM-Quantum-FoundationsDay2/
│
├── 📓 notebooks/
│   ├── 01_superposition.ipynb      ← Superposition & H gate
│   ├── 02_entanglement.ipynb       ← Bell State & CNOT
│   └── 03_quantum_circuits.ipynb   ← Multi-gate circuits
│
├── 📊 results/
│   ├── superposition_results.png
│   ├── entanglement_results.png
│   └── quantum_circuits_results.png
│
├── 🔒 .env                         ← API key (NOT pushed)
├── 🛡️ .gitignore                   ← Protects secrets
├── 📋 requirements.txt             ← Dependencies
└── 📖 README.md                    ← You are here!
```

---

## 🧠 Key Concepts Learned

| Concept | Description | Gate Used |
|---------|-------------|-----------|
| **Superposition** | Qubit exists as 0 AND 1 simultaneously | H (Hadamard) |
| **Entanglement** | 2 qubits perfectly correlated forever | CX (CNOT) |
| **Measurement** | Collapses superposition to 0 or 1 | M |
| **Toffoli Gate** | Quantum AND gate — 3 qubit operation | CCX |
| **Bell State** | Most important entangled quantum state | H + CX |

---

## 🗺️ 20-Day Sprint Progress

```
Day 01 ✅ → Quantum basics, first circuit on IBM Cloud
Day 02 ✅ → Superposition, Entanglement, Multi-gate circuits  ← YOU ARE HERE
Day 03 ⏳ → Quantum gates deep-dive: X, H, CNOT, Toffoli
...
Day 20 🎯 → 50+ job applications, LinkedIn article, DONE!
```

---

## 🔐 Security

This repo is built with security in mind:
- ✅ API keys stored in `.env` — never committed
- ✅ `.gitignore` protects all sensitive files
- ✅ Token preview only (first 8 chars) in notebook output
- ✅ AerSimulator used locally — no key needed for learning

---

## 👩‍💻 Author

**Akhila PV**
MS Data Science | VIT Chennai

[![GitHub](https://img.shields.io/badge/GitHub-Akhila707-181717?style=flat-square&logo=github)](https://github.com/Akhila707)
[![IBM Quantum](https://img.shields.io/badge/IBM%20Quantum-Active%20Trial-052FAD?style=flat-square&logo=ibm)](https://quantum.ibm.com)

---

<div align="center">

**⭐ Star this repo if you found it helpful!**

*Built with ❤️ during IBM Quantum 20-Day Career Sprint*

*"Most MS graduates cannot say they ran code on REAL quantum hardware. Use it. Every. Single. Day." 🚀*

</div>
