## 1. Create and activate your own conda environment
conda activate myenv

## 2. Install ipykernel
pip install ipykernel

## 3. Link an ipykernel to the activated conda environment
python -m ipykernel install --user --name=myenv

## 4. Select the desired kernel 
Log in OnDemand and go to the Home Page. Create a new notebook using the desired kernel. 
![image](https://user-images.githubusercontent.com/8482358/105882242-6c9e8b80-5fd3-11eb-85b5-0085509852cf.png)

## 5. Change kernel in an opened notebook
You can also change kernel for an existing notebook by following steps: Kernel -> Change kernel
![image](https://user-images.githubusercontent.com/8482358/105882850-2564ca80-5fd4-11eb-9a71-810b3279d6fe.png)
