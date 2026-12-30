# Python Projects

A collection of beginner-friendly Python projects and interactive Jupyter notebooks.

## Projects

| Notebook | Description |
|---|---|
| [ATM Machine Simulation](ATM%20Machine%20Simulation.ipynb) | A command-line ATM exercise covering PIN verification, balance checks, deposits, withdrawals, and input validation. |
| [Library Management System](Project_1_LMS.ipynb) | A small in-memory library exercise covering administrator login, book listing, adding books, issuing and returning books, and tracking issued titles. |

## Requirements

These notebooks use Python's standard library only. No third-party packages are required.

- Python 3.10 or later
- Jupyter Notebook or JupyterLab to run the notebooks interactively

## Run locally

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate
python -m pip install --upgrade pip
jupyter lab
```

Open either notebook and run its cells from top to bottom.

## Notes and limitations

- Both projects are educational console simulations. They store state in memory and reset when the notebook kernel restarts.
- The ATM notebook is not connected to a bank or payment network and must not be used with real financial credentials or transactions.
- The library notebook creates temporary administrator credentials for the current session. It is not a secure authentication system and does not persist a real user database.
- The sample book catalogue is stored in a Python dictionary; changes are lost when the kernel stops.

## Repository structure

```text
Python-Projects/
├── ATM Machine Simulation.ipynb
├── Project_1_LMS.ipynb
├── README.md
└── requirements.txt
```

## License

No license has been added. Unless a license is provided, standard copyright restrictions apply.
