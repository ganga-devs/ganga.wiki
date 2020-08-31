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

2. Developer Docs

WIP: The links will be updated to the appropriate files, after merging

# **Introduction**

This document will detail the approach and changes introduced by the database support in Ganga. The new features introduced with database support are:

1. Database Backend for Ganga CLI.
2. Database Backend for future expansion of Ganga for Centralized Deployment.

# **Changes Introduced by Database Support:**

## **Change in LifeCycle of a GangaProcess:**

1. Using a controller from [container_controllers.py](https://github.com/ganga-devs/ganga/blob/develop/ganga/GangaCore/Core/GangaRepository/ContainerControllers.py) a database instance is started.
2. `GangaRepositoryDatabase._read_master_cache()` loads `index` information of the `master` jobs at once.
3. Upon request for a `job`, `GangaRepositoryDatabase.load()` is called to load the `jobjson` from database.
4. Upon quiting, `GangaRepositoryDatabase.index_write()` saves the updated `indexes` for all the jobs.

## **[DStreamer.py](https://github.com/ganga-devs/ganga/blob/develop/ganga/GangaCore/Core/GangaRepository/DStreamer.py): Json Object Loader and Dumper functions:**

### **`Classes`:**

### **`[JsonRepresentation](https://github.com/ganga-devs/ganga/wiki/Ganga-Database)`:**

Class used by `GangaObjects` for `to_json()` method. Implementation of `to_json()` method is of 3 types:

1. `Objects.py`: This is the base implementation of the `to_json` function for all `GangaObjects`. Any object can have the either of 3 `objects` or `attributes` attached to it, following is the way to convert them to `json`:
    1. If `simple attribute` (eg, `j.name = "foo"`). The conversion is as simple as adding the `key:value` pair in to the object dict: `{"name": "foo"}`.
    2. if `component attribute` (`GangaObject` like):
        1. `GangaList`: Since a `GangaList` can have more `GangaList`s in it. `GangaLists` have a seperate implementation of the this method `to_json()`. So when a `GangaList` is found, the case comes down to: `{"attribute_name": attribute_value.to_json()}`.
        2. `GangaObject` which is not a `GangaList`: Convertion of a `GangaObject` to `json` makes use of the `JsonDumper`'s `object_to_json`.
2. `Job.py`: Just calls `to_json()` method of the its attributes.
3. `GangaList.py`: Iterates through all the elements of the `GangaList` and returns its items. If any item is a `GangaList`, it recurses and gets all the elements from that item.

### **`[JsonLoader](https://github.com/ganga-devs/ganga/wiki/Ganga-Database)`:**

Class used for loading `GangaObject`s from `json`s obtained from database retrievals. For each `GangaObject` type found in the `json` representation, an Empty Object of the type is created. All `simple attributes` are assigned to the empty object and incase of `component attributes` Empty Objects for those are created in recursion and assigned to their owner/master/parent.

### **`Functions`:**

1. `object_to_database()`:
    1. Converts the any `GangaObject` to corresponding `json` by calling the internal `to_json()` method (for more information on the method check: TBA).
    2. The `json` representation is updated in the database, if already exists else inserted into the database.
    3. Raises `DatabaseError`, when the insertion fails.
2. `object_from_database()`:
    1. Searches for the data in the database using the information from `_filter` param.
    2. If the object exists in the database, the `json` representation is converted in to a `GangaObject` If object is not found raises `DatabaseError`.
3. `index_to_database()`:
    1. Save `cache`/`index` information of `jobs` into the database.
    2. Can store single or multiple files at once.
    3. If insertion fails or returns empty set, `DatabaseError` is raised.
4. `index_from_database()`:
    1. Retrieves `index` information for the object identified by the `_filter` param.
    2. If the retrieval set is empty, raises `DatabaseError`.

## **[container_controllers.py](https://github.com/ganga-devs/ganga/blob/develop/ganga/GangaCore/Core/GangaRepository/ContainerControllers.py): Container/Database Service Controllers:**

This file consists of implementations for 4 database controllers, where each controller is responsible for starting/shutting down the database service (except in the case of a `native db`):

1. Native: The database is installed locally. In this case, the controller is a blank implementation as in most cases `ganga` would not have the rights to start/close the database service running on the system.
2. Docker
3. uDocker
4. Singularity

Each controller implements two actions:

- `start`: The action responsible for starting of the container. Any controller will implement this action in the following steps:
    1. Check if the container matched with required specs 

             `name: getConfig('DatabaseConfigurations')['containerName']`     

        exists in the container service registry.

        1.1 If does, start the container using the required command.

        1.2 If it does not, create the container using the required command.

- `quit` : The action responsible for stopping of the container. Any controller will implement this action in the following steps:
    1. Check if the container is still running

        1.1 If running, shutdown the container (and also delete the container if required)

        1.2 if not running, skip.

# Summary of the work done:

# GangaDB Project

This issue will hold the word to be done for the project, current status, and future scopes. The `[database-master](https://github.com/ganga-devs/ganga/tree/database-master)` will hold the latest changes for this feature.

# About the Project

This project aims to remove `job metadata` and `data warehousing` based persistence from file system to a database. With this, jobs information would be stored as `json` files in a database instead of `xml` files in the file-system. Following are the components of this feature:

- Replace `VStreamer` class that was responsible for information conversions in `xml` with `DStreamer` class that will do the conversions in `json` to facilitate storage in the database.
- Database functions to store and extract `json` data from the database.
- Container Controllers:
- Addition of `GangaRepositoryDatabase`, the `ganga` repository that makes use of a database to run `ganga`.
- (Future Scope, builds on the prior) Addition of `GangaRepositoryCentral`, the `ganga` repository that makes use of a database to run `ganga` for many different users at once.

## [List of PRs](https://github.com/ganga-devs/ganga/pulls?q=is%3Apr+author%3Adumbmachine):

[#1735](https://github.com/ganga-devs/ganga/pull/1735)

[#1744](https://github.com/ganga-devs/ganga/pull/1744)

[#1](https://github.com/ganga-devs/ganga/pull/1744)[751](https://github.com/ganga-devs/ganga/pull/1751)

[#1](https://github.com/ganga-devs/ganga/pull/1744)[756](https://github.com/ganga-devs/ganga/pull/1756)

[#1](https://github.com/ganga-devs/ganga/pull/1744)[757](https://github.com/ganga-devs/ganga/pull/1757)

[#1](https://github.com/ganga-devs/ganga/pull/1744)[767](https://github.com/ganga-devs/ganga/pull/1767)

## Future Work:

1. Remove `subprocess` call to check statuses of processes and instead use `psutil.`
2. Add `authentication` for database.
3. Complete `GangaRepositoryCentral` implementation.

---

Further feature requests and comments can be discussed here.