I'm having trouble issuing DIRAC commands
------------------------------
* Do you have a valid grid certificate?
* Try removing `~/.cache/Ganga` . This is where ganga caches the DIRAC environment - sometimes this can get corrupted so removing will make Ganga cache a fresh one.
* Is there something odd in your `~/.gangarc`? Move it to `~/.gangarc_backup` to get a fresh one.
* Is there something odd in your environment? Try a fresh one, without your usual `~/.bashrc'