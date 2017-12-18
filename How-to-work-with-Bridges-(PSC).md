# How to get an interactive session with GPU?
Here is how you can get allocation with GPUs (general XSEDE grant):

```
interact -A ac5616p -p GPU  --gres=gpu:p100:2
```

The number after `-A` is our grant number. It may change from year to year. The `-p` specifies the partition; for example, if you want to get a session from shared GPU's you can change it to `-p GPU-shared`. The symbols after `--gres` specifies gpu and type of graphic card (here we specified two by `p100:2`). 