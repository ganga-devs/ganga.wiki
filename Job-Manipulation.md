There are several ways to control and manipulate your jobs within Ganga. 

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
       3 |       new |     copy2 |         |     Executable |          Local |                                              |                               

```

#### Accessing Jobs in the Repository

As shown before, you can view all the jobs that Ganga is aware of using the `jobs` command. To access a specific job from the repo with the parentheses, use it's `id` number or:

```
jobs(2)
```

You can also use the square bracket (`[]`) notation to specify single jobs, lists of jobs or a job by a (unique) name:
```
jobs[2]
jobs[2:]
jobs['copy2']
```

#### Resubmitting Jobs

#### Forcing to Failed

#### Removing Jobs

#### Performing Bulk Job Operations

#### Export and Import of Jobs
