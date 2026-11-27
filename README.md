To run workbook:

1. Clone the repo:
   git clone https://github.com/Luisa-LubbersGonzalez/NEW-REPO-NAME.git
   cd NEW-REPO-NAME

2. Make a virtual environment and install the packages (inside that folder):
   python3 -m venv .venv
   source .venv/bin/activate          (Windows: .venv\Scripts\activate)
   pip install numpy scipy scikit-learn matplotlib jupyter ipykernel

3. Download the data file goodreads_reviews_spoiler.json.gz from the Goodreads
   spoiler dataset page (NOT the "raw" one) and put it in the same folder.
   Don't commit it, it's too big for GitHub (.gitignore already skips it).

4. Open the folder in VS Code (File -> Open Folder), open workbook.ipynb,
   click "Select Kernel" -> Python Environments -> pick the .venv one, then Run All.
   Loading takes a few minutes.

Prompt to give AI if it doesn't work:
"I'm setting up a Python virtual environment in VS Code to run a Jupyter notebook
for a class project. I need numpy, scipy, scikit-learn, matplotlib, jupyter and
ipykernel installed in a .venv in my project folder, and VS Code using that .venv
as the notebook kernel. Here's what I've done and the error I'm getting: ..."
