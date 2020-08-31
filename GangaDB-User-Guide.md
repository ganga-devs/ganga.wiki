! NOTE: The documentation will get a final update once the feature is merged is fully tested and  finalised.
The usage documentation can be found here: 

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

1. **Native MongoDB**: When mongodb is already installed on the system. **ganga** will simply connect the database and save information in the database.
2. **Docker Container**: If the system has `docker` installed on the system and the user has the rights to start and stop containers, this should work. Using the `docker-python` package **ganga** will manage the containers. The container makes use of volumes: `$GANGA_DIR/data/db`. For instructions to install `docker` on your system please refer this article
3. **uDocker Container**: `udocker` executable should be accessible either via `$ udocker` or `$ ./UDOCKER_LOC`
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