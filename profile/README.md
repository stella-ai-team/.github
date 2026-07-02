# 🌟 Stella AI Team Workspace

Welcome to the central hub for the Stella AI project codebases. This repository is shared among our core team to collaborate on model training, data pipelines, and experimentation.

---

## 📂 Repository Structure

To keep things organized, try to maintain this directory structure within your project folders:
* `notebooks/` - Jupyter notebooks for EDA and quick prototyping.
* `src/` - Production-ready Python modules, data loaders, and model architectures.
* `configs/` - YAML/JSON configuration files for hyperparameters.
* `requirements.txt` - Project dependencies.

---

## 🛠️ Local Environment Setup

To ensure everyone is running the exact same package versions, follow these steps when starting a project:

1. **Create a virtual environment:**
   ```bash
   python -m venv .venv

2. **Activate the environment:**
   * **Windows:** `.venv\Scripts\activate`
   * **Mac/Linux:** `source .venv/bin/activate`
3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt

## 🚀 Branching Workflow

Before pushing code, please follow our 3-person lightweight workflow:

1. **Create a branch for your task:**
   ```bash
   git checkout -b feature/your-feature-name

2. **Commit your code with clear messages:**
   ```bash
   git commit -m "feat: added preprocessing pipeline"


3. **Push your branch:**
   ```bash
   git push origin feature/your-feature-name
Open a Pull Request (PR) on GitHub: Ping a teammate for a quick review before merging to main.
