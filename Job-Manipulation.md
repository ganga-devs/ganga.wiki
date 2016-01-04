There are several ways to control and manipulate your jobs within Ganga. 

#### Accessing Jobs in the Repository

#### Copying Jobs

You can copy jobs using the `copy` method or using the cop-constructor in the Job creation. The job status is always set to `new`:

```
j = Job(name = 'original')
j2 = j.copy()
j2.name = 'copy'
j.submit()
j3 = Job(j, name = 'copy2')
jobs

Ganga Out [3]: 
Registry Slice: jobs (4 objects)
--------------
    fqid |    status |      name | subjobs |    application |        backend |                             backend.actualCE |                       comment 
-------------------------------------------------------------------------------------------------------------------------------------------------------------
       0 | completed |           |         |     Executable |          Local |                       epldt017.ph.bham.ac.uk |                               
       1 | completed |  original |         |     Executable |          Local |                       epldt017.ph.bham.ac.uk |                               
       2 |       new |      copy |         |     Executable |          Local |                                              |                               
         |       new |     copy2 |         |     Executable |          Local |                                              |                               

```

#### Resubmitting Jobs

#### Forcing to Failed

#### Removing Jobs

#### Performing Bulk Job Operatins

#### Export and Import of Jobs
