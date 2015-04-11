Here is a step-by-step guide to reducing some DIS data from start to finish with *SPECTRA*. Note, this entire process is reproduced in the [autoreduce](https://github.com/jradavenport/spectra/wiki/autoreduce) helper function. In this simple example we'll assume you have all the needed calibration files in the working directory, that you are on a linux/mac for a couple shell commands, and that there is only 1 science frame to analyze. We will only do the RED chip in this case. The procedure is identical for the BLUE chip, but due to different Signal/Noise or color of the source some parameters may need tweaking.


# Organizing the data to reduce
First we need to create some lists to group the calibration files (flats, biases). Note, darks are currently not supported explicitly. In your terminal you might say:

````bash
ls flat.0*r.fits > rflat.lis
ls bias.0*r.fits > rbias.lis
````


# Make master calibration files
We'll switch to Python from here on. You might want to save these commands in a script that you could run again. As in IRAF, we must combine the biases and flats that will be applied to the science frame.
````python
import spectra

bias = spectra.biascombine('rbias.lis', trim=True)

flat,fmask_out = spectra.flatcombine('rflat.lis', bias, trim=True, 
                                 mode='spline', response=True, display=True)
````
Now there should be newly created files named **FLAT.fits** and **BIAS.fits** in your directory. Note all the extra keyword arguments (aka "kwargs") for  `flatcombine`, which are used for removing the flatfield lamp's spectrum (called RESPONSE in IRAF).

Next, let's define the wavelength solution that will be used for our science image. This is the most tedious manual step. We'll mimic IRAF and do the "identify" manually. While *SPECTRA* can do this automatically (set `interac=False`), the solution is often too crude for science use. If you have previously done the manual identify and picked out lines, you can skip the identify step by setting `previous=True`. We'll start with a random guess at the `fit_order` parameter, but if `interac=True` then we'll be prompted to adjust this interactively.

````python
HeNeAr_file = 'HeNeAr.0030r.fits'
wfit = spectra.HeNeAr_fit(HeNeAr_file, trim=True, fmask=fmask_out,
                          interac=True, mode='poly', fit_order=5)
````


# Reduce the science image
This is the "reduction" step, where we actually remove the bias and flat from the science image, and divide by the exposure time. The result is an image with units of counts/second.
````python
# the science image file name
spec = 'object.0035r.fits'

# open the image, get a couple important numbers
raw, exptime, airmass = spectra.OpenImg(spec, trim=True)

# remove bias and flat, divide by exptime
data = ((raw - bias) / flat) / exptime
````

If we wanted to look at this image in python, you might do this:
````python
import numpy as np
import matplotlib.pyplot as plt

plt.figure()
plt.imshow(np.log10(data), origin='lower',aspect='auto',cmap=cm.Greys_r)
plt.show()
````

# Find and trace the spectrum aperture
````python
        # with reduced data, trace the aperture
        if (i==0) or (trace1 is False):
            trace = ap_trace(data,fmask=fmask_out, nsteps=ntracesteps,
                             recenter=trace_recenter, interac=trace_interac)

        # extract the spectrum, measure sky values along trace, get flux errors
        ext_spec, sky, fluxerr = ap_extract(data, trace, apwidth=apwidth,
                                            skysep=skysep,skywidth=skywidth,
                                            skydeg=skydeg,coaddN=1)

        xbins = np.arange(data.shape[1])
        if display is True:
            plt.figure()
            plt.imshow(np.log10(data), origin='lower',aspect='auto',cmap=cm.Greys_r)
            plt.plot(xbins, trace,'b',lw=1)
            plt.plot(xbins, trace-apwidth,'r',lw=1)
            plt.plot(xbins, trace+apwidth,'r',lw=1)
            plt.plot(xbins, trace-apwidth-skysep,'g',lw=1)
            plt.plot(xbins, trace-apwidth-skysep-skywidth,'g',lw=1)
            plt.plot(xbins, trace+apwidth+skysep,'g',lw=1)
            plt.plot(xbins, trace+apwidth+skysep+skywidth,'g',lw=1)

            plt.title('(with trace, aperture, and sky regions)')
            plt.show()


        wfinal = mapwavelength(trace, wfit, mode='poly')

        # plt.figure()
        # plt.plot(wfinal,'r')
        # plt.show()

        # subtract local sky level, divide by exptime to get flux units
        #     (counts / sec)
        flux_red = (ext_spec - sky)

        # now correct the spectrum for airmass extinction
        flux_red_x = AirmassCor(wfinal, flux_red, airmass,
                                airmass_file=airmass_file)

        # now get flux std IF stdstar is defined
        # !! assume first object in list is std star !!
        if (len(stdstar) > 0) and (i==0):
            sens_flux = DefFluxCal(wfinal, flux_red_x, stdstar=stdstar,
                                   mode='spline',polydeg=12)
            sens_wave = wfinal

        elif (len(stdstar) == 0) and (i==0):
            # if 1st obj not the std, then just make array of 1's to multiply thru
            sens_flux = np.ones_like(flux_red_x)
            sens_wave = wfinal

        # final step in reduction, apply sensfunc
        ffinal,efinal = ApplyFluxCal(wfinal, flux_red_x, fluxerr, sens_wave, sens_flux)

````