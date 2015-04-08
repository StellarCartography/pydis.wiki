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

These are the minimum arguments you need to supply to make autoreduce work. Some notes on each one:

- reduce the RED and BLUE channels in DIS separately!
- the object list should *first* include the standard star, then all the targets to reduce
- the keyword arg `stdstar` should be set to the name of the standard star from [https://github.com/jradavenport/spectra/tree/master/resources/onedstds/spec50cal](spec50cal)
- the flat and bias lists should just be simple lists of all corresponding images to combine
- the HeNeAr lamp image is applied to *all* images, both standard and target frames. This does not produce the best wavelength stability, and observers will probably want to take HeNeAr frames after each target or regularly throughout the night. Supporting multiple HeNeAr images is a future goal!


*Many* keywords are available to customize the `autoreduce` function for most needs. Here is the full definition list with default parameters. (Note, even more args and kwargs are available for the individual functions that autoreduce calls)

````python
def autoreduce(speclist, flatlist, biaslist, HeNeAr_file,
               stdstar='', trace1=False, ntracesteps=15,
               airmass_file='kpnoextinct.dat',
               flat_mode='spline', flat_order=9, flat_response=True,
               apwidth=8,skysep=3,skywidth=7, skydeg=0,
               HeNeAr_prev=False, HeNeAr_interac=False,
               HeNeAr_tol=20, HeNeAr_order=3, displayHeNeAr=False,
               trim=True, write_reduced=True,
               display=True, display_final=True):
````

#### Manually reduce stuff
You can also use each component of the reduction process. For example, if you wanted to combine all your flat and bias frames:

````python 
bias = spectra.biascombine('biaslist.txt')
flat, mask = spectra.flatcombine('flatlist.txt', bias)
````

The resulting flat and bias frames are returned as numpy arrays. By default these functions will write files called **BIAS.fits** and **FLAT.fits**, unless a different name is specified using the `output = 'file.fits'` keyword.
Note also that `flatcombine` returns both the data array and a 1-d "mask" array, which determines from the flat the portion of the CCD that is illuminated.