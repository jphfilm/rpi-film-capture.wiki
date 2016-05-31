##Or, things I did badly that you should avoid.

###Use a stepper, NOT a DC gear motor!
For a long time, I used a small 12V DC motor, and managed its speed using PWM from the Pi; I assumed that stepper motors would be too complex and expensive.  This worked reasonably well and I captured quite a few reels this way.  However, the motor speed and the capture speed both varied occasionally due to mechanical or software reasons, so the motor speed needed to be set much slower than the *average* capture time, in order to accommodate this variation (otherwise we'd miss a frame or worse, snap a photo as the projector is changing frames.
But it turns out that stepper motors (of the needed size) are very affordable, and are easily controlled via python. 

###Careful with your light source
I tried an LED light source but could not get natural-looking colors even after ; the spectra of some LEDs just doesn't match that of the R/G/B sensors on the camera, and so some colors 'pop' unnaturally while others are unnaturally muted.
I'd still like to find a LED source that works well, but for now I'll be sticking with halogen. It leans toward the red end of the spectrum but its high [CRI] works well.
###DC Power source
Make sure your power source is true DC:  At least one small 12V 'wall wart' I tried seemed to work fine to light my halogen bulb, but it was pulsing (I assume at the mains frequency of 60hz).  The rolling shutter of the Pi Camera picked this up, and so the resulting captures would seem to have a pulsing, jello-like effect.  A larger power source made this problem go away.
###Diffuser
Keep your diffuser close to your film: Mine is less than a cm away.  The more direct the light, the more dust and imperfections will show up.
###Avoid sharpening!
I originally had the pi Camera set up at a sharpness of '0', instead of the lowest value '-100'.  But I think the internals of the still port still perform some artificial sharpening on images at this setting.  For a normal photograph, this looks fine.  But many older 8mm films have large, prominent grain; even mild sharpening can accentuate this grain, making it much more distracting than it was on the original film and making it difficult for any post-processing software to remove.

#On cleaning film
(to write later)

Much more to add here, including re: optics.