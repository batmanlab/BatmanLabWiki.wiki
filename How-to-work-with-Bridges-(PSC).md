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

