Ganga can be instructed to do many things after a job completes. Each object can be added to the `postprocessors` field of the `Job` object and they will be carried out in order. The available Post-Processing options are detailed below:

## Mergers

A merger is an object which will merge files from each subjobs and place it the master job output folder. The method to merge depends on the type of merger object (or file type). For example, if each subjob produces a root file 'thesis_data.root' and you would like this to be merged you can attach a RootMerger object to your job:
```
j.postprocessors.append(RootMerger(files = ['thesis_data.root'],ignorefailed = true,overwrite = true))
```

When the job is finished this merger object will then merge the root files and place them in j.outputdir. The ignorefailed flag toggles whether the merge can proceed if a subjob has failed. The overwrite flag toggles whether to overwrite the output if it already exists. If a merger fails to merge, then the merger will fail the job and subsequent postprocessors will not run. Also, be aware that the merger will only run if the files are available locally, Ganga won't automatically download them for you (unless you use Tasks) to avoid running out of local space. You can always run the mergers separately though:
```
j.postprocessors[0].merge()
```

There are several mergers available:

#### TextMerger
```
TextMerger(compress = True) 
```
Used for merging .txt,.log .. etc. In addition to the normal attributes, you can also choose to compress the output with 

#### RootMerger
```
RootMerger(args = '-T')
```
Used for root files. In addition to the normal attributes, you can also pass additional arguments to hadd.

#### CustomMerger
A custom merger where you can define your own merge function. For this merger to work you must supply a path to a python module which carries out the merge with
```
CustomMerger().module = '~/mymerger.py'
```
In mymerger.py you must define a function called merge(file_list,output_file), e.g:
```
import os
def mergefiles(file_list,output_file):
      f_out = file(output_file,'w')
      for f in file_list:
            f_in = file(f)
            f_out.write(f_in.read())
            f_in.close()
      f_out.flush()
      f_out.close()
```
This function would mimic the TextMerger, but with more control to the user. Note that the overwrite and ignorefailed flags will still work here as a normal merger object. 

#### SmartMerger

The final merger object which can be used is the SmartMerger(), which will choose a merger object based on the output file extension. It supports different file types. For example the following SmartMerger would use a RootMerger for 'thesis_data.root' and a TextMerger for 'stdout'.
```
SmartMerger(files = ['thesis_data.root','stdout'],overwrite = True)
```

Note that:
```
j.postprocessors.append(SmartMerger(files = ['thesis_data.root','stdout'],overwrite = True))
```
is equivalent to doing:
```
j.postprocessors.append(TextMerger(files = ['stdout'],overwrite = True))
j.postprocessors.append(RootMerger(files = ['thesis_data.root'],overwrite = False))
```
However in the second instance you gain more control as you have access to the Root/TextMerger specific attributes, but at the expense of more code. Choose which objects work best for you.

## Checkers

#### FileChecker

#### RootFileChecker

#### CustomChecker

## Notifier
