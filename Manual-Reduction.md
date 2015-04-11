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
*SPECTRA* will pull the very rough wavelength solution out of the header, take a slice through the image, and show you the 1-d emission line spectrum. Click on prominent peaks in the image (sample arc lamp spectra for DIS is provided by APO [here](http://www.apo.nmsu.edu/arc35m/Instruments/DIS/#4p2)), then in the Python terminal type the wavelength of the line you identified and press <return>. Each line is fit with a Gaussian to find the exact center. Repeat this until you've identified as many lines as you can. If you mess one up, click on it and enter a "d" for the wavelength. 

After the lines are identified, you need to fit a smooth function between them. The polynomial fit and residual will be shown. Close this window and then in the terminal answer the question: should the polynomial order be changed (if so, enter an integer number) or is it OK (if so, enter a "d" for done)? 

*SPECTRA* will then trace these lines along the y-axis, producing a full 2-d wavelength solution for the image.


# Reduce the science image
This is the "reduction" step, where we actually remove the bias and flat from the science image, and divide by the exposure time. The result is an image with units of counts/second.
````python
# the science image file name
spec = 'object.0035r.fits'

# open the image, get the data and a couple important numbers
raw, exptime, airmass = spectra.OpenImg(spec, trim=True)

# remove bias and flat, divide by exptime
data = ((raw - bias) / flat) / exptime
````

You should also read in and reduce the flux standard star the same way:
````python
# the flux standard file name
stdspec = 'Feige34.0065r.fits'
stdraw, stdexptime, stdairmass = spectra.OpenImg(stdspec, trim=True)
stddata= ((stdraw - bias) / flat) / stdexptime
````

If we wanted to look at the science image in python, you might do this:
````python
import numpy as np
import matplotlib.pyplot as plt

plt.figure()
plt.imshow(np.log10(data), origin='lower',aspect='auto',cmap=cm.Greys_r)
plt.show()
````

# Find and trace the spectrum
Examining the image above you should see the bright horizontal spectrum across the chip. We want to quantify this shape, tracing the flux across the chip along the wavelength dimension. If the target is bright and the spectrum is not too curved, this should be pretty simple! If there are multiple objects on the slit (multiple bright horizontal streaks in the image) then you want to select the target manually (`interac=True`). 

Set `display=True` to see the trace over-plotted on the image. Make sure it doesn't wander. If it's not accurate enough, adjust the number of steps. For low Signal/Noise images, sometimes you have to use small values like `nsteps=7` to trace the spectrum.
````python
# trace the science image
trace = ap_trace(data, fmask=fmask_out, nsteps=50, interac=False, display=True)

# trace the flux standard image
stdtrace = ap_trace(stddata, fmask=fmask_out, nsteps=50, interac=False, display=True)
````

Now we extract the observed spectrum along this trace, for both the reduced object and the flux standard spectra. The result is a 1-d spectrum made by summing up the flux in each column in a range of +/- the aperture width. The sky is determined by fitting a polynomial along the column in two regions near the trace. Important consideration: if you choose a large sky region, or separate it a lot from the aperture, the sky will not be a good fit. This is because the HeNeAr lines (lines of constant wavelength) are bent and not perfectly vertical on the chip. Thus it is good to choose a small sky region. The `skydeg` parameter is the polynomial order to fit between the sky regions in each column. The default is `skydeg=0`, which is simply a median. A sky value at each pixel along the trace is returned. This routine also computes a flux error at each pixel along the trace.
````python
ext_spec, sky, fluxerr = ap_extract(data, trace, apwidth=5,skysep=1,
                                    skywidth=7, skydeg=0)
ext_std, stdsky, stderr = ap_extract(stddata, trace, apwidth=5,skysep=1,
                                     skywidth=7, skydeg=0)

# subtract the sky from the 1-d spectrum
flux_red = (ext_spec - sky) # the reduced object
flux_std = (ext_std - stdsky) # the reduced flux standard
````



````python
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