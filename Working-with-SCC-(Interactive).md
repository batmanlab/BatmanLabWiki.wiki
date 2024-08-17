## Interactive Jobs 
### Single GPU
qrsh -P batmanlab -l h_rt=13:00:00 -pe omp 8 -l mem_per_core=4G -l gpus=1 -l gpu_c=6.0

-P: Project
h_rt: #hours you want to use
gpu_c: Which particular gpu you want, usually 6.0, 7.0, 7.5, 8.0, 8.5

### Multiple GPU
qrsh -P batmanlab -l h_rt=13:00:00 -pe omp 8 -l mem_per_core=4G -l gpus=4 -l gpu_c=7.0

## Check all the jobs submitted by you
qstat -u shawn24

## All available GPUS
qgpus -V

## BatmanLab path
/restricted/projectnb/batmanlab
Create a folder with your BuID in this directory. 

## Datasets:
/restricted/projectnb/batmanlab/shared/Data/

## Running Jupyter
Go to [scc-ondemand.bu.edu](https://scc-ondemand.bu.edu/) and follow the below setting (change `Working Directory` to your path):
<img width="1008" alt="Screenshot 2024-08-17 at 3 38 00 PM" src="https://github.com/user-attachments/assets/102ce608-ba02-4e2e-ba0d-13e143ff37d4">

## Running VScode
Go to [scc-ondemand.bu.edu](https://scc-ondemand.bu.edu/) and follow the below setting (change `Working Directory` to your path):

<img width="1054" alt="Screenshot 2024-08-17 at 3 38 53 PM" src="https://github.com/user-attachments/assets/3f26e116-392a-4682-bb3a-a83d837ac5f9">

You can directly code in VS Code server.


