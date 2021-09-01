## 1. Log in PSC (bridges2)
Command: \
ssh USERNAME@bridges2.psc.edu

Note: \
You need to specify the node name, e.g., br011. The account you should use is your PSC account, not your XSEDE account. Also, creating public/private key for PSC is highly recommended to void entering password every time.

## 2. asc170022p grant
```
interact -A asc170022p -p GPU-small --gres=gpu:1 -N 1 -t 08:00:00 --ntasks-per-node=2
```
* `-A`: project id
* `-p`: partition name (choose `GPU`, `GPU-small` or `GPU-shared` depending on your usage)
* `-t`: time (8 hours max limit)
* `--gres=gpu:n`: Specifies the number of GPUs requested. Valid choices for 'n' are 1-8. (Note the "--" for this option)
* `-N`: number of nodes
* `--ntasks-per-node`: Number of cores to allocate per node [set this value high if you are running into memory issues]


## 3. BatComputer
```
interact -A bio170034p -p BatComputer --gres=gpu:rtx5000:1 -N 1 -t 8:00:00 --ntasks-per-node=2
```
With a specific GPU
* `--gres=gpu:rtx[GPU type]:n`: GPU type can be `5000` or `6000` \

Without a specific GPU
* `--gres=gpu:n`