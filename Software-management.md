# Software management

## Using GCC9 

On Spider we have multiple GCC versions. The gcc 4.8 will still be the default compiler in the system, but the user will be able to enable the full toolchain for gcc 9 with the following command:

```sh
scl enable devtoolset-9 bash
export PATH="/opt/rh/devtoolset-9/root/usr/bin:${PATH}"

``` 

## Using the Intel compiler 

On Spider we provide access to the Intel compiler. We have installed Intel Parallel Studio XE Cluster Edition for Linux 2019 on the login node that is connected to our license server. In order to test access and set the environment to use the intel compiler, run the command:

```sh
. /opt/intel/parallel_studio_xe_2019/bin/psxevars.sh intel64
```


