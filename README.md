# Quantum Skool notebooks

Runnable code for the study notes on [quantumskool.com](https://www.quantumskool.com). One folder per topic. Each notebook matches the interactive visualization on its study note, so you can check every number you see there.

| Topic | Notebook | Open |
|---|---|---|
| The Bloch sphere | [bloch-sphere/bloch_sphere.ipynb](bloch-sphere/bloch_sphere.ipynb) | [Colab](https://colab.research.google.com/github/AdnanSattar/quantumskool-notebooks/blob/main/bloch-sphere/bloch_sphere.ipynb) |
| Single-qubit gates are rotations | [single-qubit-gates/single_qubit_gates.ipynb](single-qubit-gates/single_qubit_gates.ipynb) | [Colab](https://colab.research.google.com/github/AdnanSattar/quantumskool-notebooks/blob/main/single-qubit-gates/single_qubit_gates.ipynb) |

## Run locally

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

The notebooks use [Qiskit](https://www.ibm.com/quantum/qiskit) and run on a laptop simulator. Nothing here needs quantum hardware.
