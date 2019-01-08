The advantage of using DBMI cluster is that we won't be charged but it is much smaller in terms of number of nodes available (not computing power). Please use DBMI for development purposes.

# DBMI Cluster

Project id: bi561ip

## CPU Node
This is how you can get an interactive session on a CPU node:
```
interact -A bi561ip -p DBMI  -t 08:00:00 --ntasks-per-node=28 -N 1
```
* -A: project id
* -p: partition name
* -t: time (8 hours max limit)
* -N: number of nodes
* --ntasks-per-node: Number of cores to allocate per node [set this value high if you are running into memory issues]

One DBMI CPU node have 128 GB memory/node, 28 cores/node, 8TB on-node storage and 168 max nodes.
## p100 GPU Node 
This is how you can get an interactive GPU session with DBMI cluster:

```
interact -A bi561ip -p DBMI-GPU --gres=gpu:p100:1
```
Note that the grant number has changed and argument for the `-p` has changed too. Here, we are asking for one `p100` GPU.

## titan-xp GPU node 

# Bridge cluster
## GPU Node 
Here is how you can get allocation with GPUs (general XSEDE grant):

```
interact -A ac5616p -p GPU  --gres=gpu:p100:2
```

The number after `-A` is our grant number. It may change from year to year. The `-p` specifies the partition; for example, if you want to get a session from shared GPU's you can change it to `-p GPU-shared`. The symbols after `--gres` specify gpu and type of graphics card (here we specified two by `p100:2`). 

# Run jupyter notebook on an interactive node

### login the an interactive GPU node
```
interact -A bi561ip -p DBMI-GPU --gres=gpu:p100:1
```

### set runtime directory, do not forget, otherwise you will get a runtime error!!!
```
export JUPYTER_RUNTIME_DIR=~/.jupyter
```

### start jupyter notebook
```
jupyter notebook
```

# Submit a job
```
#!/bin/sh
jobName=ctcogan_train
logDir=/pghbio/dbmi/batmanlab/mgong1/expDir/${jobName}
for jobId in 1
do
    if [ ! -d "${logDir}" ]; then
        mkdir ${logDir}
    fi
    outFile=${logDir}/output_${jobName}${jobId}.log
    errorFile=${logDir}/error_${jobName}${jobId}.log
    echo submit ${jobName}${jobId}
    echo ${outFile}
    echo ${errorFile}
    #sbatch -A bi561ip -p DBMI-GPU --gres=gpu:p100:2 -n 10 -o ${outFile} -e ${errorFile} -t 48:00:00  ${jobName}.sh
    sbatch -A ac5616p -p GPU --gres=gpu:p100:2  -o ${outFile} -e ${errorFile} -t 48:00:00  ${jobName}.sh
done
```