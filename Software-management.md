# Software management

## Using GCC9 

On Spider we have multiple GCC versions. The gcc 4.8 will still be the default compiler in the system, but you can switch to version gcc 9 with the following command:

```sh
scl enable devtoolset-9 bash
export PATH="/opt/rh/devtoolset-9/root/usr/bin:${PATH}"

``` 

## Using the Intel compiler 

On Spider we provide access to the Intel compiler. We have installed Intel Parallel Studio XE Cluster Edition for Linux 2019 on the login node that is connected to our license server. In order to test access and set the environment to use the intel compiler, run the command:

```sh
. /opt/intel/parallel_studio_xe_2019/bin/psxevars.sh intel64
```

## OpenMPI, netcdf and hdf5 

We have installed the default rpm packages. The available libraries can be found as:

```sh
#rpm -qa | grep [package], e.g.
rpm -qa | grep netcdf
#rpm -ql [package version], e.g.
rpm -ql netcdf-4.3.3.1-5.el7.x86_64
```

For any other libraries not included in the default installation please contact our support team.
