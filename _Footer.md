# _5-Minute Romp through the IP_

_5-Minute Romp through the IP_ is a video by nuclear physicist, artist, and educator Dan Sandin. The experimental short cult classic first appeared in 1973 as a part of research at the Electronic Visualization Laboratory (EVL) at the School of Art & Design at the University of Illinois at Chicago. The instructional video of Sandin modulating a live feed of himself is meant to help others learn the process of making and using their own “patch” programmable Image Processor (IP). Specifically, it manipulates the gray level information of multiple video inputs and ends with the color encoder. To continue this project a digital MaxMsp/Jitter patch is currently under development for public usage.


[5 Minute Romp thru the IP](https://www.youtube.com/watch?v=8qh6jRzjmcY) 3:52 min (1973) 

Technically it was an extension of the [Moog audio synthesizer](https://www.moogaudio.com/en/all/modular-synths) applied to video. Sandin demonstrates the routing of the camera signal through several basic modules of the IP, “producing a ‘primitive’ vocabulary of the effects specific to video.” It is a pioneering example in experimental video processing for utilizing real-time image processing. Like many art videos it has several versions and edits. Currently the “official” 5 minute video is in the archive of the [Video Data Bank](https://www.vdb.org/artists/dan-sandin). An 3:52 excerpt from EVL is available on youtube. A longer slightly different edit is available through [Old Skool Revolutionaries - Jon Cates](https://vimeo.com/51021775) (2003) (6:40- 12:00). The immediacy of the live video responding to the cables being connected and dials adjusted illustrates the beginning of interactive video. As Sandin states in another edit of the introduction, “One way to look at this machine or for that matter any process in the universe is to distinguish it into a set of classes that have to do with input, processes and outputs” (7:11 -7:23 [Old Skool](https://vimeo.com/51021775)). 5-Minute Romp was recorded at (EVL) at the University of Chicago where Sandin had academic financial support from 1971 to 1973. In that two year period he designed and built the Color IP. A DIY [Distribution Religion](http://criticalartware.net/DistributionReligion/DistributionReligion.pdf) manual of instructions (117 pages) for how to build the IP and the instructional video above was disseminated. Sandin believes in the idea any individual or nonprofit should be able to use technology such as his IP.  More than 20 copies were made, the first by artist Phil Morton.
 Sandin Image Processor with complex oscillators patch ([full size photo](https://www.flickr.com/photos/r00s/17016562038/))

Stills from Morton’s Colorful Colorado made on the IP 


Oscillator diagrams of the IP set up with various “patches” configured. ([www.flickr.com/photos/r00s/17016562038/](http://www.flickr.com/photos/r00s/17016562038/).)

# Transcript of 5-Minute Romp Video

Sandin: “5-minute romp through the image processor, the function is not to explain it carefully so one would be able to walk up to it and use it, there will be lots of details ignored, but by explaining it to some degree of detail to give a concept of how it works. First of all it's, a compact way of saying what it is, is to say that it is a general-purpose analog computer, a general-purpose patch programmable, meaning program by patch cables analog computer analog to distinguish it from what is normally called a computer which is a digital computer which is a kind of thing that does your bills  (physical gesture - reach for coffee cup and pick up)
and payrolls and does information storing and retrieval and stuff like that, this is another breed of computer entirely called an analog computer and it's optimized. What makes it different than most general-purpose analog computers is that this one is optimized for processing video information for processing television information although it also can process sound or any other signal, within some restrictions. For instance, the comparator, which is this unit here I'm now running a signal from the camera input into the comparator and then into this output module and if I switch the process signal, you see something like a Kodalith turned all black and white except that I can very easily adjust the gray level words that transition is made. Now that's one primitive processing step. 


# Comparator (1:39)

Another primitive processing step is the function generator which I will transfer to now and with that you see I can adjust the continuous transfer gray levels, there's a white area, little gray area, and black area. Pretty much effects that are like solarization but somewhat more complicated. 

# Function Generator (1:59)

# Value Scambler (2:24)

The value scrambler which is this module here I’m patching in here and out here, I’ll turn to that process. What that does is divide the value region up into 8 separate value regions and I have independent control out of each one of those value regions. I'm going down now and adjusting them from white to black or playing with them from white to black. This module like other modules, the knobs also can be done by control voltage, which allows for more complex interaction. There are several other modules which I’m going to skip over very quickly. 

# Adder Multiplier (2:51)

One of which is the adder multiplier and this allows for very simple combinations of images for instance I can use it, for instance, to fade from one image to another, but because these are also voltage controllable I can have that function performed by control voltage, which presently is being generated up here by an oscillator. I can vary the frequency with that kind of thing happens. 

# Adder Multiplier (3:09)
 
I also can generate standard special-effects as I called them like this is for instance a key and they all can be generated with this adder multiplier, which is kind of a ubiquitous utility module allows combining signals in both simple and complex ways. 

Turn your sets to color now. 
# Color Encoder EVL edit (3:26)

More snapshots, more or less what I've been up to with the color IP. Since the color IP was finished, if it's finished, since it was finished, since the color module was finished at the end of summer, they're mostly little snapshots so kind of extractions of experiments. I haven't gotten yet done heading excuse or wanted to put together a complete entity” (0:00-3:53 min).

(Below are images from the unofficial version of 5-min)


Color Encoder Old skool edit ([4:50](https://vimeo.com/540137977))


Color Encoder Old skool edit ([4:55 min](https://vimeo.com/540137977)) 

Color Encoder Old skool edit ([5:03](https://vimeo.com/manage/videos/540137977))


Digital Sandin Image Processor (IP) MaxMsp Patch 





Screenshot of Sandin patch MaxMsp. An image from the manual is used as the background 

Analog patches have evolved in 2021 into a program(s) called Max/Msp/Jitter and Pure Data. Below is an example from MaxMsp/Jitter recreating the same patches as Sandin’s IP Color Processor. There are differences and limitations however as research continues they may be resolved. In the spirit of Sandin’s “Distribution Religion” the patch will be available to download and learn from. Using MaxMsp 8, here are screenshots of the patch. Note the cables and inlets and outlets of the objects. These are digital symbolic representations of the analog patch cable and modules.

Screenshot of MaxMsp/Jitter Sandin patch output - Patch cords in MaxMsp 

Camera Input


 Function Generator 
 


Comparator





Adder Multiplier



Edge Emphasizer - Differentiator 





Analog Patches on Sandin IP 
Analog patches on the Sandin IP ([full size photo EVL](https://www.evl.uic.edu/research/1934))
More technical details on the patches Sandin demonstrates are provided in a document on the [Vasulka website](http://www.vasulka.org/archive/Artists6/Sandin/IPstatement.pdf) which explains each patch in detail beyond the Sandin instructional video introduction. The words below are reprint from the original [Sandin manual](http://www.vasulka.org/Kitchen/PDF_Eigenwelt/pdf/132-135.pdf): “An NTSC Color sync generator, analog processing modules and a NTSC Color encoder built around a Sony color camera encoder board, formed the''IP ``. 
As demonstrated in his 5-min Romp Sandin’s original patches can be separated into these parts.
Camera Input
Adder Multiplier
Comparator
Amplitude Classifier
Differentiator ( Edge Emphasizer )
Function Generator
Color Encoder 
Oscillator

Using the Adder/ Multiplier a complex number combinations can be made. 
1)  A camera processor/sync stripper - takes a black and video signal DC restores it, and outputs an amplified version without sync. 
2) Adder / Multiplier - Allows the combination, inversion mixing and keying of multiple image sources . The adder section can "superimpose" and inverts the image polarity of incoming signals . The multiplier takes the two summed video sources, and forms a linear mix between them . The mix or control signal is externally supplied. A fast, changing control acts as a gate or "key control". A slower changing control input causes a soft mixing of the video inputs. A static control signal, turns the multiplier into a "fader" unit, fading between the two sets of inputs. 
3) Comparator - Two inputs A and B are sent to a high gain video amplifier. This "discrete digital" output is developed if A is greater than B, and runs at video speeds. With the comparator output sent to the control gate of the Adder/Multiplier, a hard-edge keyer is formed. 
4) Amplitude Classifier - A string of comparators is assembled to compare an input video signal against a ladder of brightness levels. The output of the classifier is 8 discrete "digital" channels, forming a set of intensity bands, corresponding to 8 contiguous grey levels evenly spaced from black to white. 
5) Differentiator - this module generates an output signal based on the rate of change of the input signal. Six inputs with progressively larger time constants, respond to the edge rates of the input source. The shorter time constants respond to sharp horizontal edges, the larger time constants respond to softer edges
6) Function Generator - a non-linear amplifier with an effect "more complex and controllable than photographic solarization" . Adjustments for negative, positive and near zero signals are adjusted through `- knob controls on the front panel 
7) Reference Module - a collection of 9 potentiometers, with nine corresponding output jacks. The potentiometers dialed control voltages needed to drive other analog processing modules. 
8) Oscillator - A voltage controlled oscillator with sine, square and triangle outputs made available. The oscillator can be externally triggered to lock the oscillator phase to horizontal or vertical sync. 

Sandin Image Processor Experiments, September 2014 (0:43) (https://vimeo.com/106705564)


9) Color encoder - an RGB to NTSC encoder, used as the final output stage . Was constructed from a Sony DXC500B color camera encoder PC board . Two outputs were present . A luminance output from the summed Red, Green and Blue inputs, and a color NTSC video signal formed by the R,G,B inputs . Wiring from the amplitude classifier results in a "threshold based colorizes". When driven from multiple Adder/Multipliers a combination of monochrome and color images is formed from oscillator waveforms and camera based sources. 
10) NTSC Color Sync Generator - standalone NTSC color sync generator, develops all needed synchronizing or sync signals to run the IP . Composite Sync, Blanking, Burst-Flag and Subcarrier form the set of timing needed by the color encoder module . Horizontal and Vertical Drive signals are also generated to drive the timing of external black and white camera sources . 
11) Power Supply - supplied all need power voltages to run the processing modules . +12, -12, +5, -5, and +14 were developed and run out on a "power bus" connecting the modules together.
Sandin Image Processor Set Up

Flowchart of modules (http://www.vasulka.org/Kitchen/PDF_Eigenwelt/pdf/132-135.pdf)
 
Analog IP Modules System constructed by Dick Sippel 1992 

Analog IP Modules  excerpts of description by Jeffrey Schier, in Pioneers of Electronic Art, 1992. System configuration at Institute for Electronic Arts (http://www.experimentaltvcenter.org/descriptions-image-processor#Sandin%20Image)

Manual for Oscillators Patch with Diagrams


Video for effects for The Dan Sandin IP Processor can be modulated with simple, complex and daisy chained oscillators patches as written up by James Connolly illustrates the patches with diagrams on how to connect the cable between modules. Diagrams of the input module and adder/ multiplier are included too. (https://www.flickr.com/photos/r00s/17016562038/)


(https://jameshconnolly.com/sandin-ip-doc.html)


At the basis of real time video processing and computer vision is the gray scale. As the MaxMsp help manual explains, the object “jit.rgb2luma converts a 4-plane char ARGB (alpha, red, blue, green) matrix into a 1 plane char monochrome matrix containing the luminosity of the the original matrix using the equivalent L =(299 * R value) + (.587 * G value) + (.114 * B value). When an image is processed to black and white and maintains its luminosity as described it provides the basis for how computers “see” by differentiating between edges and thresholds. 


References


evltube. “5 Minute Romp thru the IP.” YouTube, YouTube, 13 Dec. 2007, [www.youtube.com/watch?v=8qh6jRzjmcY](http://www.youtube.com/watch?v=8qh6jRzjmcY).

“Five-Minute Romp through the IP.” Five-Minute Romp through the IP | Video Data Bank, [www.vdb.org/titles/five-minute-romp-through-ip](http://www.vdb.org/titles/five-minute-romp-through-ip).

Menkman Roͬͬ͠͠͡͠͠͠͠͠͠͠͠sͬͬ͠͠͠͠͠͠͠͠͠aͬͬ͠͠͠͠͠͠͠. “Dan Sandin IP Processor.” Flickr, Yahoo!, 3 Apr. 2015, [www.flickr.com/photos/r00s/17016562038/](http://www.flickr.com/photos/r00s/17016562038/).

“Sandin Image Processor (IP).” Evl, [www.evl.uic.edu/research/1934](http://www.evl.uic.edu/research/1934).

“Synthesis: Processing and Collaboration.” Media Burn Archive, 23 June 2017,  [mediaburn.org/video/synthesis-processing-and-collaboration/](http://mediaburn.org/video/synthesis-processing-and-collaboration/)

“Descriptions of the Image Processor.” The Experimental Television Center, Experimental Television Center, 17 May 2011, [www.experimentaltvcenter.org/descriptions-image-processor](http://www.experimentaltvcenter.org/descriptions-image-processor).

evltube. “5 Minute Romp thru the IP.” YouTube, YouTube, 13 Dec. 2007, [www.youtube.com/watch?v=8qh6jRzjmcY](http://www.youtube.com/watch?v=8qh6jRzjmcY).

jonCates. “Old Skool Revolutionaries - JonCates (2003).” Vimeo, 12 Apr. 2021, [vimeo.com/51021775](https://vimeo.com/5102177).

Vasulka.org. VASULKA.ORG www.vasulka.org/.
http://www.vasulka.org/archive/Artists6/Sandin/IPstatement.pdf
http://www.vasulka.org/Kitchen/PDF_Eigenwelt/pdf/132-135.pdf


j__connolly. “Sandin Image Processor Experiments, September 2014.” Vimeo, 16 Apr. 2021, [vimeo.com/106705564](https://vimeo.com/106705564).

References


Vasulka.org. VASULKA.ORG www.vasulka.org/.
http://www.vasulka.org/archive/Artists6/Sandin/IPstatement.pdf
http://www.vasulka.org/Kitchen/PDF_Eigenwelt/pdf/132-135.pdf



External Links


“5 Minute Romp thru the IP.” YouTube, YouTube, 13 Dec. 2007, [www.youtube.com/watch?v=8qh6jRzjmcY](http://www.youtube.com/watch?v=8qh6jRzjmcY).

Long, Amanda. “Unofficial 5 Min Romp.” Vimeo, 22 Apr. 2021, [vimeo.com/540137977](http://vimeo.com/540137977).