One of the main benefits of Ganga is that you can submit to different clusters/systems (in Ganga, these are termed backends) by only changing one or two lines in your scripts. Though there are often very different ways of submission for each backend, Ganga tries to hide this as much as possible. We'll cover the main options in Ganga Core below but to get a full list, use:

```
plugins("backends")
```

## Local Backend

This is the default and refers to the machine that Ganga is running on. The job will be spawned as a separate process, independent of Ganga. Typical usage is:

```
j = Job()
j.backend = Local()
j.submit()
```

There are no editable options for the object itself but there are two config options that you can view with `config(Local)`.

## Batch Backends

Ganga supplies backend objects for most of the major batch systems around - LSF, PBS and  Condor. You should obviously use the one that is relevant to the system you are running on. Typical usage is detailed below though as with all these, you can get more help using `help(<backend>)` and `config.<backend>`:

#### LSF
The default setup will work for LSF set up at CERN but you can change the patterns searched for in the output of the LSF commands if these are different in your particular setup.
```
j = Job()
j.backend = LSF()
j.backend.queue = '1nh'
```

#### PBS
Very similar to the LSF backend, this is setup by default to submit to a typical Torque/Maui installation but again, can easily be changed to reflect your specific setup:
```
j = Job()
j.backend = PBS()
j.submit()
```

#### Condor
Condor is a little different than the other backends but should still submit to most typical installations. There is also a requirements object that can be used to specify memory, architecture, etc.
```
j = Job()
j.backend = Condor()
j.backend.getenv = True  # send the environment to the host
j.backend.requirements.memory = 1200
j.submit()
```

## LCG Backends

There are several ways to submit 'directly' to the LCG grid through Ganga that detailed below. However, all these require that you have a Grid Proxy available. Ganga will check if you have a proxy when it needs it and prompt to create one if it's not available. To set your config correctly, use the following:

```
```

#### LCG backend

#### ARC backend

#### CREAM backend

## Dirac Backend

To submit to a Dirac instance is a little different due to the additional options that need to be provided for the proxy. These will depend somewhat on your Dirac instance but for the one hosted by GridPP, use the following settings:

```
```

Then, to submit to Dirac, you do as before:

```
```

## Remote Backend

This backend allows you to submit a job 'through' a gateway host. IT IS CURRENTLY BEING FIXED!!!