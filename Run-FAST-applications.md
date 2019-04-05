The [fast-submit](https://github.com/paoloviviani/FAST/blob/master/bin/fast-submit) script can be used to launch FAST applications using a number of launchers as following:
```
fast-submit -l [mpi,local,slurm] -H <hostfile> -n <number of workers> <executable>
```
The hostfile is required only for MPI. The number of workers must match the one defined in the topology.

The file [config.json](https://github.com/paoloviviani/FAST/blob/master/bin/config.json) can be used to specify environment variables to be passed to individual processes, although they can be passed using the `--env KEY=VALUE` argument. The hash makes the launcher ignore an entry.