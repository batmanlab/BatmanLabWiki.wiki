The advantage of using DBMI cluster is that we won't be charged but it is much smaller. Please use DBMI for development purposes.

# How to get an interactive GPU session with DBMI cluster?
The general command is the same:

```
interact -A bi561ip -p DBMI-GPU --gres=gpu:p100:1
```
Note that the grant number has changed and argument for the `-p` has changed too. Here, we are asking for one `p100` GPU.

# How to get an interactive GPU session with Bridge cluster?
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
for jobId in 0
do
    if [ ! -d "${logDir}" ]; then
        mkdir ${logDir}
    fi
    outFile=${logDir}/output_${jobName}${jobId}.log
    errorFile=${logDir}/error_${jobName}${jobId}.log
    echo submit ${jobName}${jobId}
    echo ${outFile}
    echo ${errorFile}
    sbatch -A bi561ip -p DBMI-GPU --gres=gpu:p100:1 -n 10 -o ${outFile} -e ${errorFile} -t 48:00:00  ${jobName}.sh
    sbatch -A ac5616p -p GPU-shared --gres=gpu:p100:1  -o ${outFile} -e ${errorFile} -t 48:00:00  ${jobName}.sh
done
```