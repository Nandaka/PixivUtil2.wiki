# Running in Windows with uv:
1. Install Git using powershell
   `winget install --id Git.Git -e --source winget`
2. Install uv using powershell
   `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`
3. Close and re-open the terminal/powershell window.
4. Clone the repositories
   `git clone https://github.com/Nandaka/PixivUtil2.git`
5. CD to the created folder
   cd PixivUtil2`
6. Create venv
   `uv venv`
7. Sync the dependencies
   `uv sync`
8. Run the script
   `uv run .\PixivUtil2.py`

# Visual Studio Code
1. Get Visual Studio Code here: https://code.visualstudio.com/
2. Install the required Extensions:
   1. ms-python.python
3. Install `flake8` and/or `pycodestyle` as the linter.
   1. Configure to ignore E501,E128,E127