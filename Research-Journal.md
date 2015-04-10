### April 10 Meeting:  
Doug and I made 2 new files, lcexperiments and timesexperiments to tamper with the light curves and times we're reading in. We read these into transit.py but got stuck on line 41 when we tried to define leastsq but didn't have enough arguments for lc.

### Week 4
Simple transit models.

Design your own function that makes simulated transit light curves. It doesn't need to be fancy, but it should take a vector of times as an input, and give out a vector of fluxes that look like a transit. There should be arguments to your function that change the depth of the transit and the duration of the transit. 

Create a function called `transit()`, using this as your template to start: 

```python
def transit(t, depth, duration):
    """
    Parameters
    ----------

    t : array
        array of times of each flux measurement

    depth : float
        depth of the transit

    duration : array
        duration of the transit (in the same unit of time as the `t` vector)
    """

    ... # Put your code in here!

    return something
```

Don't do any geometry or math or thinking about planets to come up with this function. Only remember that you're manipulating an array of numbers. You want to make an array of numbers that is unity in most places, except at the transit where there's a decrease in the flux by the amount encoded by `depth`, and for a duration `duration`. That's all you need to code for now!

If you get a transit function working, make a script that plots this transit model over the sample data. The sample data are two new files for you to pull: 
>  regression/fluxes_20150213.txt
>  regression/times_20150213.txt

These are fluxes and times for a transit. Load the files using the following format: 
```python
fluxes = np.loadtxt("fluxes_20150213.txt")
```
Fiddle with your depth and duration parameters to make a by-eye best fit to the data. If you get this far, then use `leastsq()` to have scipy solve for the best-fit parameters like we did last week. 

If you're interested in learning how the transit models actually work, check out an introduction by [Winn 2011](http://arxiv.org/abs/1001.2010) and the cornerstone paper [Mandel & Agol (2002)](http://arxiv.org/abs/astro-ph/0210099).
#####Doug
So Ada and I struggled a bit with the transit function. Here's a little bit that I have been bashing my head at for longer than I care to admit.
```python
import numpy as np

def transit(t, depth, duration):
    transitflux=np.ones(t,dtype=np.float)
    transdrop=depth*np.ones(duration,dtype=np.float)
    offset = 10
    for i in range(0, len(transdrop)):
        transitflux[i+offset]-=transdrop[i]
    return transitflux
```
This does roughly what you wanted it to and I added an offset variable in the function to shift the transit through the times. Without it I would be stuck with fitting transits to the beginning of the data set. Would it make sense to just include offset as an additional parameter? Let me know if this is kind of what you were thinking! I may try to script it up with the example data sets as well in the next couple hours.
***

### Week 3
Optimization for general functions, update proposal for Q2 resubmission.

Independent work: make your own false time-series data (combinations of trigonometric and polynomial functions, for example) and then use `scipy.optimize.leastsq()` to solve for your input parameters.

***

### Week 2
Intro to optimization in Python, working with light curves

Independent work: Reread the [chi^2 notebook](http://nbviewer.ipython.org/github/bmorris3/SPAMS/blob/master/proposals/chi2.ipynb). Make some fake data with random normal noise, use [`np.polyfit()`](http://docs.scipy.org/doc/numpy/reference/generated/numpy.polyfit.html) to fit the fake data and show that you can recover the functional form of the data.

Questions: 
##### Doug
I can't imagine that an n-order polynomial does very well for most data sets. Don't remember if we have talked about this or not, but it seems like we need a more general method of approximating any sort of function. Fourier series have been popping up all over the place in my classes right now and I was wondering if we will be using it as a more general method and how it fares. If we are, is there a function built into numpy/matplotlib that does it for us?

***

### Week 1
Photometry, discussion of light curves, [OSCAAR](https://github.com/OSCAAR/OSCAAR)

Independent work: Get to know the [`reduction.py`](https://github.com/bmorris3/SPAMS/blob/master/agileanalysis/reduction.py) script, play with its guts in iPython so when we start picking it apart next week you will be more familiar with it.

Questions: 
##### Ada
This isn't directly related to reduction.py but it's something in my class that I was wondering about.  I'm taking the Astro 497 (astrobio and planetary science) class with David Catling and we were actually talking about baby hot Jupiters early in a solar system's formation, and why they can exist so close to large stars. So apparently these giant planets can get pushed inward towards the star and if there are no breaks in the gas disk around the star, they can move inwards towards the star very quickly and fall into the star.  He said that this is why we can see heavier metals inside stars.  This made sense to me but was also kind of disappointing because it means that the stars we are looking at may just have things heavier than H and He in them because earlyish in the life of the star, a planet fell into it.  So the chances of us finding a star with observed metals in its atmosphere, but the planet actually existing and not having been sucked into the star millions or billions of years ago seems quite small. 

Stuff in the code I have questions about: 

1. What is [`expdur` (line 81)](https://github.com/bmorris3/SPAMS/blob/master/agileanalysis/reduction.py#L81) supposed to be for? When I ran the code it gave me a matrix with all 0s.

    * That is a vector that was intended to be filled with the durations of each exposure. The line you're referring to is just setting up the vector to be filled in later with meaningful values, and I think the script just isn't filling in that vector right now (because I didn't actually need it).

2. How did you pick the smoothing constant? In the code it's 2.5. Also, would it make any sense to use different smoothing constants over the course of a night? Because  I thought that we would need different smoothings (this is a good word) depending on things like airmass and how high the star is in the sky.

    * The smoothing constant is chosen experimentally -- you can turn [`trackplots`](https://github.com/bmorris3/SPAMS/blob/master/agileanalysis/reduction.py#L86) to `True` and see how the tracking algorithm is working. If it is finding centroids well, you used a good smoothing constant and if not, you should try a different one. If the centroiding algorithm is centering on noise instead of the star, you need to increase the smoothing constant. 

3.  Question because of my stats class: so in the code you made a line of best fit by defining regression coefficients. I'm pretty sure it's for minimizing error between airmass and the light curve, correct me if I'm wrong. However this isn't too good especially for outliers, which we definitely have in our photometry data.  [Line 214](https://github.com/bmorris3/SPAMS/blob/master/agileanalysis/reduction.py#L214) also makes a value for chi squared but it is commented out, why? Also, how hard would it have been to use ANOVA (I only know 1 way anova so far) to determine the variance in the data?

    * This is a great question. We'll be talking about this at this week's meeting.

4. [Line 316](https://github.com/bmorris3/SPAMS/blob/master/agileanalysis/reduction.py#L316) `from scipy import filters`.  What does filters do? I get that it has something to do with graphing the data, because you use some kind of gauss filter, I assume to fit the data to a normal distribution?

    * I import the `filter` module from `scipy` for the method [`filters.gaussian_filter1d()`](http://docs.scipy.org/doc/scipy/reference/generated/scipy.ndimage.filters.gaussian_filter1d.html). This is a function that takes a vector of yours (flux time-series vector) and convolves it with a Gaussian kernel. This has the effect of smoothing the light curve out by effectively averaging over a window that extends a few sigma from each point. I used that filter here on the raw light curve to look for trends in what's happening on time-scales longer than one exposure. The noise can deceive your eyes into finding patterns in the data, so the smoothed light curve is a little better at showing you what's going on under the noise.

5.  [Line 74 and 75](https://github.com/bmorris3/SPAMS/blob/master/agileanalysis/reduction.py#L74-75), fluxes and error are the same. Why?

    * Because I'm initializing the matrices in that step. 

***

```python
print 'Hello world'
```