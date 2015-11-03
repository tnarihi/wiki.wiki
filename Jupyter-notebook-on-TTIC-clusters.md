#### At slurm node
```sh
srun JUPYTER_RUNTIME_DIR=$SOMEWHERE ipython notebook --ip=`hostname` --port=${<arbitrary server port>}
```

#### At client side
* SSH port forwarding
```sh
ssh -L ${<arbitrary client port>}:${<compute node>}:${<server port>} ${<slurm login node>}
```

* Connect on browser via `http://localhost:<client port>/`
