Welcome to the CodetoCodons wiki!

# Application Structure & Page Routing

This page explains the overall structure of the **Code to Codons** application and how the different interactive tools are organized and connected using `main.py`.

---

## `main.py`

The `main.py` file is the central script that launches the app and handles page routing. It imports all available modules and displays them in a sidebar menu.

Each tool in the application is structured as its own module and contains an `app()` function, which is called dynamically based on user selection.

---

## Available Pages

The following pages are registered in the `PAGES` dictionary:

```python
PAGES = {
    "Home": home,
    "BaseWarp Game": basewarp,
    "DNA to Protein Simulator": dnatoprotein_simulator,
    "Mutation Explorer": mutation_explorer,
    "Stability Matrix": stability_matrix,
}
```

These correspond to Python files such as `home.py`, `basewarp.py`, etc. Each file defines its own interactive Streamlit interface.

---

## Modular Design

Each tool or app is implemented as a standalone module with its own logic and UI. This keeps the codebase organized and makes it easy to:

- Add new features or tools
- Maintain or update individual components
- Keep each file focused on a single task

To add a new tool:

1. Create a new file (e.g., `my_tool.py`)
2. Define an `app()` function inside it
3. Import the module in `main.py` and add it to the `PAGES` dictionary:

```python
import my_tool
PAGES["My Tool"] = my_tool
```
