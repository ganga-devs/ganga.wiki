One of the main benefits of Ganga is it's ability to split a job description across many subjobs, changing the input data or arguments appropriately for each. Ganga then keeps these subjobs organised with the parent master job but keeps track of all their status, etc. individually. There are two main splitters that are provided in Ganga Core which are detailed below.

## GenericSplitter

The `GenericSplitter` is a useful tool to split a job based on arguments or parameters in an application or backend. You can specify whatever attribute you want to split over within the job as a string using the `attribute` option. A typical example using the basic Executable application is to produce subjobs with different arguments:

```
j = Job()
j.splitter = GenericSplitter()
j.splitter.attribute = 'application.args'
j.splitter.values = [ ['hello', 1], ['world', 2], ['again', 3] ]
j.submit()
```

This produces 3 subjobs with the arguments:
```
echo hello 1    # subjob 1
echo hello 2    # subjob 2
echo hello 3    # subjob 3
```

Check the output of each to make sure!

There may be times where you want to split over multiple sets of attributes though, for example the `args` and the `env` options in the `Executable` application. This can be done with the `multi_attrs` option that takes a dictionary with each key being the attribute values to change and the lists being the values to change. Give the following a try:
```
j = Job()
j.splitter = GenericSplitter()
j.splitter.multi_attrs = { 'application.args': ['hello1', 'hello2' ],
                           'application.env':  [{'MYENV':'test1'}, {'MYENV':'test2'}] }
```

This will produce subjobs with the exe and environment:
```
echo hello1 ; MYENV = test1  # subjob 1
echo hello2 ; MYENV = test2  # subjob 2
```

## GangaDatsetSplitter

The `GangaDatasetSplitter` is provided as an easy way of splitting over a number input data files given in the `inputdata` field of a job. The splitter will create a subjob per GangaDataset and then additionally, keep the maximum number of files per subjob to the given value (default is 5). A typical example is:

```
j = Job()
j.application.exe = 'more'
j.application.args = ['__GangaInputData.txt__']
j.inputdata = [ GangaDataset( files=LocalFile('*.txt') ), 
                GangaDataset( files=LocalFile('*.sh') ) ]
j.splitter = GangaDatasetSplitter()
j.splitter.files_per_subjob = 2
j.submit()
```

This will produce at least 2 subjobs with additional subjobs if there are more than 2 `txt` or `sh` files. If you check the output you will see the list of files that each subjob was given.

## Post Processors