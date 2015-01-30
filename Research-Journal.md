### Week 2
Intro to optimization in Python, working with light curves

Independent work: 

Questions: 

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

3.  Question because of my stats class: so in the code you made a line of best fit by defining regression coefficients. I'm pretty sure it's for minimizing error between airmass and the light curve, correct me if I'm wrong. However this isn't too good especially for outliers, which we definitely have in our photometry data.  [Line 214](https://github.com/bmorris3/SPAMS/blob/master/agileanalysis/reduction.py#L214) also makes a value for chi squared but it is commented out, why? Also, how hard would it have been to use ANOVA (I only know 1 way anova so far) to determine the variance in the data?

4. [Line 316](https://github.com/bmorris3/SPAMS/blob/master/agileanalysis/reduction.py#L316) `from scipy import filters`.  What does filters do? I get that it has something to do with graphing the data, because you use some kind of gauss filter, I assume to fit the data to a normal distribution?

5.  [Line 74 and 75](https://github.com/bmorris3/SPAMS/blob/master/agileanalysis/reduction.py#L74-75), fluxes and error are the same. Why?
***
