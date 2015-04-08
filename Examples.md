#### Auto-reduce my data!

The goal is to make SPECTRA as easy to use while observing as possible. Here is an example of a script you might run over and over throughout the night to reduce all your data:

````python 
# if SPECTRA isn't in the currnet working directory, add to path
import sys
sys.path.append('/path/to/spectra/')

# must import, of course
import spectra
    
# reduce and extract the data with the fancy autoreduce script
spectra.autoreduce('objlist.r.txt', 'flatlist.r.txt', 'biaslist.r.txt', 'HeNeAr.0005r.fits',
                   stdstar='fiege34')
````

More information on the `autoreduce` function can be found at [this page on the wiki](https://github.com/jradavenport/spectra/wiki/autoreduce).


#### Manually reduce stuff
You can also use each component of the reduction process. For example, if you wanted to combine all your flat and bias frames:

````python 
bias = spectra.biascombine('biaslist.txt')
flat, mask = spectra.flatcombine('flatlist.txt', bias)
````

The resulting flat and bias frames are returned as numpy arrays. By default these functions will write files called **BIAS.fits** and **FLAT.fits**, unless a different name is specified using the `output = 'file.fits'` keyword.
Note also that `flatcombine` returns both the data array and a 1-d "mask" array, which determines from the flat the portion of the CCD that is illuminated.