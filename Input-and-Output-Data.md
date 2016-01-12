Ganga tries to simplify sending input files and getting output files back as much as possible. You can specify not only what files you want but where they should be retrieved/put. There are three fields that are relevant for your job:

1. Input Files  
    Files that are sent with the job and are available in the same directory on the worker node that runs it
2. Input Data  
    A list of files that the job will run over but which are NOT transferred to the worker. Instead, a flat text file is created on the worker (`__GangaInputData.txt__`) that lists the paths of the given input data. This is useful to access files from Mass or Shared Storage without copying the files.
3. Output Files  
    The name, type and location of the job output

