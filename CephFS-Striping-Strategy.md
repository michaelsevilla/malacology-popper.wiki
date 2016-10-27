# CephFS Striping Strategy

This is a collection of experiments that explore CephFS's striping strategy as a means to scale-up the storage on individual database nodes. 

## Setup

1. Download, compile, and start Ceph. If you are starting on a clean machine, we suggest using our Docker images for building Ceph.

    ```bash
    msevilla@pl3:~$ git clone --recursive https://github.com/ceph/ceph.git
    msevilla@pl3:~$ docker run --rm -it --privileged \
      --name ceph-dev \
      --volume `pwd`/ceph:/ceph \
      --entrypoint /bin/bash \
      cephbuilder/ceph:jewel
    root@574a341df1b8:/ceph# 
    ```

    A description of what the Docker commands are doing is beyong in the scope of this tutorial -- but if you want more info, checkout the [docker-cephdev wiki](https://github.com/systemslab/docker-cephdev/wiki).