## Run jupyter notebook on an interactive node

### login the an interactive GPU node
interact -A bi561ip -p DBMI-GPU --gres=gpu:p100:1

### set runtime directory, do not forget, otherwise you will get a runtime error!!!
export JUPYTER_RUNTIME_DIR=~/.jupyter

### start jupyter notebook
jupyter notebook
