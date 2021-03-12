# Software management

## Using GCC9 

On Spider we have multiple GCC versions. The gcc 4.8 will still be the default compiler in the system, but you can switch to version gcc 9 with the following command:

```sh
source scl_source devtoolset-9
export PATH="/opt/rh/devtoolset-9/root/usr/bin:${PATH}"
``` 

## Using the Intel compiler 

On Spider we provide access to the Intel compiler. We have installed Intel Parallel Studio XE Cluster Edition for Linux 2019 on the login node that is connected to our license server. In order to test access and set the environment to use the intel compiler, run the command:

```sh
source /opt/intel/parallel_studio_xe_2019/bin/psxevars.sh intel64
```

## OpenMPI, netcdf and hdf5 

We have installed the default rpm packages. The available libraries can be found as:

```sh
#rpm -qa | grep [package], e.g.
rpm -qa | grep netcdf
#rpm -ql [package version], e.g.
rpm -ql netcdf-4.3.3.1-5.el7.x86_64
```

To enable `mpirun` command add the following line in your script or bashrc:

```sh
export PATH=$PATH:/usr/lib64/openmpi/bin/
```

## virtual environments with Python

To install and use non-standard system libraries while using python you can create a virtual environment in you software / home folders. The software and home folders in the user spaces are available on each worker node, so they will also be available as configured in your jobs.

Virtual environment example:

```sh
virtualenv -p python2 ~/python2_env
source ~/python2_env/bin/activate
pip install matplotlib
python 
>>>import matplotlib
```

For any other libraries not included in the default installation please contact our support team.
