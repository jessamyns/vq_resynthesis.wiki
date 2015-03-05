##  Spectral Envelope Extraction: LPC, Cepstra

### LPC

LPC analysis finds a specified number of formant peaks within a sound. Usually the most effective way to do this (I think) is to downsample the sound, then estimate the number of formants you will find (e.g. you expect to find 5 formants up to 5000 Hz). You can then estimate the spectral envelope based on those peaks. Inverse filtering the original sound through the LPC-derived spectral envelope gives you an estimation of the "source" signal, which can then be filtered through other spectral envelopes. 

It seems to me that once you are estimating a high enough order polynomial, you should get a pretty good fit, but maybe there are issues with overfitting. I have not had much success with high-order estimation (in Praat) unless dealing with a very limited sound sample (e.g. a steady-state vowel); I think the issue is that it's hard to accurately estimate the order of polynomial/number of formants when you have a less constrained frequency range. 

#### LPC in Praat

I am very familiar with this; I've included a sample that creates a /da-ga/ continuum by manipulating F2 via LPC resynthesis. I don't imagine this will be very useful to you, so I haven't included anything else, but if for any reason any other Praat-based examples would be helpful, I can make them.

#### LPC in Matlab

There is lots of documentation on this, but I was never able to use it successfully. See links below.

#### LPC in Python

I hadn't looked into this at all, but just did a quick google search and found a sample script that estimates formants using LPC. I tested it out and it seems to work, although I haven't looked into it closely. Uses the scikit talkbox module.

### Cepstral envelope estimation

In this method, spectral envelope is estimated using MFCCs. I was able to extract the envelope last fall using one of the examples below (in Matlab). Once that's done, it seems like the filtering of the "source" should be no different than as discussed above for LPC, right? 

### Concretely

So, what I would like to do is just be able to filter a given sound through a given spectral envelope (analogous to what I can do in Praat, but using a spectral envelope approximated via MFCCs instead of via LPC formants). When I have some time, I will play around with the python toolbox, which I haven't looked at before, and see if I can make any more progress. 

## Links
### Audio signal processing
[Spectral Audio Signal Processing by Julius Smith](https://ccrma.stanford.edu/~jos/sasp/): See especially [Spectral Envelope Extraction](https://ccrma.stanford.edu/~jos/sasp/Spectral_Envelope_Extraction.html)

### Python
[Python speech features](https://github.com/jameslyons/python_speech_features)

### Examples
[LPC Analysis in Matlab - from Mathworks help page:](http://www.mathworks.com/help/dsp/examples/lpc-analysis-and-synthesis-of-speech.html)

[Spectral envelope extraction via cepstral coefficients: Matlab](https://ccrma.stanford.edu/~jos/SpecEnv/LPC_Envelope_Example_Speech.html)

[Lots of Matlab scripts, including LPC-MFCC conversion](http://labrosa.ee.columbia.edu/matlab/rastamat/)


