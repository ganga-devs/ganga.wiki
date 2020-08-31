With the completion of [GSoC 2020 project](https://hepsoftwarefoundation.org/gsoc/2020/proposal_GangaPersistency.html), **ganga** project now supports the usage of databases to store job information instead of saving them as files in the `gangadir` folder. To upgrade and get the new features, install **ganga** from the feature branch `[database-master](https://github.com/ganga-devs/ganga/tree/database-master):`

1. Install from source

    ```bash
    # clone the repository
    $ git clone https://github.com/ganga-devs/ganga
    $ git checkout database-master
    # install the package
    $ python setup.py install
    ```

2. Install using pip from source

```bash
$ pip install https://github.com/ganga-devs/ganga/tree/database-master/archive/master.zip
```

3. Install from `pypi`:

```bash
# this is not supported yet
```

Once **ganga** installed on the system, its time to choose the backend/database installation. The following database sources are supported:

1. **Native MongoDB**: When mongodb is already installed on the system. **ganga** will simply connect the database and save information in the database. [Instruction to install `mongodb` for most OSes](https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-ubuntu-18-04).
2. **Docker Container**: If the system has `docker` installed on the system and the user has the rights to start and stop containers, this should work. Using the `docker-python` package **ganga** will manage the containers. The container makes use of volumes: `$GANGA_DIR/data/db`. 

     1. [For instructions to install `docker` for most OSes.](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04)

     2. Download/Pull `mongo` container from the registry.

    ```bash
    $ docker pull mongo:latest
    ```

3. **uDocker Container**: `udocker` executable should be accessible either via `$ udocker` or `$ UDockerlocation/udocker` where `UDockerlocation` is obtained from `.gangarc`. 

    1. [Instructions to install udocker](https://github.com/indigo-dc/udocker/blob/master/doc/installation_manual.md).

    2. Download/Pull `mongo` container from the registry.

    ```bash
    $ udocker pull mongo:latest
    ```

4. **Singularity Containers**:
    1. Instructions to install [`singularity containers`](https://singularity.lbl.gov/install-linux).
    2. Download the `mongodb` `sif` file from [here](https://drive.google.com/uc?id=1Z7k9LoFxGQKMjLzoe1D_jL9m5ReeixXk) or using `gdown`

    ```bash
    # download the container image
    $ pip install gdown
    $ gdown https://drive.google.com/uc?id=1Z7k9LoFxGQKMjLzoe1D_jL9m5ReeixXk
    ```

    3. Move the downloaded file into the `$GANGADIR` folder:

    ```bash
    $ GANGADIR=~/gangadir
    $ mv mongo.sif $GANGADIR/
    ```

Once the backend is chosen with the required `mongo` installation, update your `.gangarc` with the arguments:

```bash
# the config is shortened for brevity.

#  Selection of database for ganga
[DatabaseConfigurations]
#  Docker Image for the database
baseImage = mongo
#  Database Controller [Native, Docker, uDocker, Singularity]
controller = udocker
#  name of database
dbname = gangadbtest
```

`ganga` will now tread the config upon startup:

```bash
# starting ganga with the above rc file
$ ganga
```

Ganga will start the container with random free ports on the OS to avoid clash.