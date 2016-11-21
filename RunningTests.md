The new Ganga testing system is based upon py.test.

In order to run this you will need to have available all of the external python modules as described in the packages requirements.txt.
(How you chose to do this is beyond the scope of this, but sufficed to say if you did `pip install ganga` you _should_ have these available).

To run a test run:

```
py.test ./Ganga/test/GPI/someTest.py
```

I'll describe in more detail how the tests run in a further edit - rcurrie