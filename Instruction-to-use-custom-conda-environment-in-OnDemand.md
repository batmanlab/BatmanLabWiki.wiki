## 1. Create and activate your own conda environment
conda activate myenv

## 2. Install ipykernel
pip install ipykernel

## 3. Add an ipykernel linked to the conda environment
python -m ipykernel install --user --name=myenv