The advantage of using DBMI cluster is that we won't be charged but it is much smaller in terms of number of nodes available (not computing power). Please use DBMI for development purposes.

# DBMI Cluster

Project id: bi561ip

## CPU Node
This is how you can get an interactive session on a CPU node:
```
interact -A bi561ip -p DBMI  -t 08:00:00 --ntasks-per-node=28 -N 1
```
* `-A`: project id
* `-p`: partition name
* `-t`: time (8 hours max limit)
* `-N`: number of nodes
* `--ntasks-per-node`: Number of cores to allocate per node [set this value high if you are running into memory issues]

One DBMI CPU node have 128 GB memory/node, 28 cores/node, 8TB on-node storage.

In DBMI partition we have 8 such nodes.
## p100 GPU Node 
This is how you can get an interactive GPU session with DBMI cluster:

```
interact -A bi561ip -p DBMI-GPU --gres=gpu:p100:1 -N 1 -t 08:00:00 
```
Note that the argument for the `-p` has changed.
* `--gres=gpu:p100:1` [the gpu: type of gpu: number of gpus]:  Here, it requests  p100 GPU node with 1 gpu.

One p100 GPU node have 2 gpus each with 16 GB GPU-memory and 32 cores.

In DBMI-GPU partition we have 2 such nodes (dgpu001 and dgpu002)


## titan-xp GPU node 
This is how you can get an interactive GPU session with DBMI cluster:

```
interact -A bi561ip -p DBMI-GPU --gres=gpu:titan-xp:2 -N 1 -t 08:00:00 
```
* `--gres=gpu:titan-xp:2`:  requests the use of  titan-xp GPU node with 2 gpu's.

One titan-xp GPU node have 8 gpus each with 12 GB GPU-memory.

In DBMI-GPU partition we have 2 such nodes (dgpu003 and dgpu004)

# Bridge cluster

Project id: ac5616p (general XSEDE grant)

## GPU Node 
Here is how you can get allocation with GPUs:

```
interact -A ac5616p -p GPU --gres=gpu:p100:2 -N 1 -t 08:00:00 
```

* The number after `-A` is our grant number. It may change from year to year. 
* The `-p` specifies the partition; for example, if you want to get a session from shared GPU's you can change it to `-p GPU-shared` and similarly for small-gpus `-p GPU-small`
* There are 2 kinds of gpus in this partition
1. p100: [`--gres=gpu:p100:2`] maximum 2 gpus per node
2. k80: [`--gres=gpu:k80:4`] maximum 4 gpus per node

## GPU-AI Node 
Use volta16 if you want to use jupyter notebook(Reference:https://www.psc.edu/bridges-ai-early-users)
For example:
```
interact -A ac5616p -p GPU-AI --gres=gpu:volta16:1 -N 1 -t 08:00:00
```
Otherwise, you can use volta32 if needed
```
interact -A ac5616p -p GPU-AI --gres=gpu:volta32:2 -N 1 -t 08:00:00 
```

* There are 2 kinds of gpus in this partition
1. volta32: [`--gres=volta32:2`] maximum 16 gpus per node, with 32 GB memory/gpu. There is 1 such node in partition GPU-AI
2. volta16: [`--gres=gpu:volta16:4`] maximum 8 gpus per node, with 16 GB memory/gpu. There are 8 such nodes in partition GPU-AI.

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