# verity-cs178-group67

# Team Members:

- Anish Bhandarkar
- Ethan Wibowo Nguyen
- Zachary Niu
- Nathan Stevens

# Dataset

We are using the `Fashion-MNIST` dataset for our data visualization.

Citation
```
Han Xiao and Kashif Rasul and Roland Vollgraf, Fashion-MNIST: a Novel Image Dataset for Benchmarking Machine Learning Algorithms, arXiv, cs.LG/1708.07747
```

## Setup

Python version to match the one we use in class: `3.14.10`
Packages:
- jupyter
- ipykernel
- numpy
- matplotlib
- scikit-learn

To set up the environment to run the notebooks like we have on the virtual lab, I find it easiest to use [`uv`](https://docs.astral.sh/uv/) and vscode

1. clone repo and cd into it
2. `uv sync`
3. open vscode
4. Ctrl+Shift+P and execute `Python: Select Interpreter`, direct it to `.venv/bin/python`
5. Open a notebook, if it asks you to select a kernel direct it to the python 3.14 one in `.venv/bin/`

