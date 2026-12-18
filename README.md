## Simple DVC setup 

### Steps
---

1. Created a uv project by using `uv init`.

2. Install dvc in the `.venv` by running the following command in the terminal

>```bash
>uv add dvc
>```
 
3. Ran `data.py` which creates a CSV file `sample_data.csv`  and saved it in :file_folder: `data/`.

4. Ensure the :file_folder: `data/` is not tracked by git since we are going to track with dvc and dvc doesnt allow scm tracking by others.

5. Run the following set of commands in terminal

```bash
dvc init
dvc add data   # DVC picks up the data folder and creates a .dvc