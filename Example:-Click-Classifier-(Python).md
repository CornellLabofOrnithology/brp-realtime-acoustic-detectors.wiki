# Building the Classifier

Okay, so we can detect all kinds of click-y noises. But let's say we live in a universe where all clicks are either “snaps” or “claps”, defined as having most of their energy above and below 6000 Hz respectively.

Since we already have our python classifier wrapper, let's use it.

Make a directory for it:

```bash
> mkdir -p ~/classifiers/click/click && cd ~/classifiers/click/click
```

create a file called classify.py (remember the naming convention from the Python classifier?), and put this in it:

```python
import numpy as np
def init(name):
    state = {}
    params = {'NFFT':1024, 'thresh': 6000}
    state['params'] = params
    state['win'] = np.hanning(params['NFFT'])
    return state

def classify(data,rate,state):
    params = state['params']
    nfft = params['NFFT']
    th = params['thresh']
    rng = th/2

    # find the time centroid of the squared data
    data = np.square(data)
    cix = np.floor(np.mean((data / np.mean(data)) * np.arange(len(data)) - nfft/2))
    
    cix = np.clip(cix, 0, len(data) - nfft)

    # find the spectrum of the data in a window around the centroid
    B = np.absolute(np.fft.rfft(data[cix:cix+nfft] * state['win']))
    B[0:3] = 0;

    # find the frequency centroid, and score based on distance to
    # clap/snap threshold
    f = np.mean((B / np.mean(B)) * np.arange(len(B))) * rate / nfft
    score = 0.5 + np.clip(np.absolute(f - th), 0, rng) / (2*rng)

    if f > th:
        label = 'snap'
    else:
        label = 'clap'

    return (score, label,label)

if __name__ == "__main__":
    import sys
```

This is not a tutorial on numpy programming, but numpy is easy enough to use that you can pretty much see what's going on just by reading the code.

Now, cd back up to ~/classifiers/click, and copy the python classifier .so file into that directory.

We make a symbolic link to python.so from click.so.
```bash
> cd ~/classifiers/click; ln -s python.so click.so
```

That's all we need to use our new classifier. RADd will look in the classifiers directory for a classifier called "click" since we specified that we wanted the "click" detector. Further, all files associated with a plugin by convention live within the classifiers directory in a directory named for that plugin, so "click.so" gets it's own directory called "click" where "classify.py" lives.

Go back to the detector directory (with our special config file), and run run_detect again.

```bash
> cd ~/detectors/click
> run_detect -d -a pulse -f rd.conf
```

Now, you might see output that looks like this:

```bash
creating detector "click" ...
creating classifier "click" ...
4800
module_path = /home/matt/brpcode/linux/classifiers/click/click
module_name = classify
audio driver: pulse ((null))
creating pulse driver
starting pulse audio driver...
detector initialized and running.
authorizing...
setting name...
context ready!
score from detector = 6.771512
7485.88390813
(0.74764731802232598, 'snap', 'snap')
classified score = 7.476473
writing event with score 7.476473, (null)
writing file click_0000000087.aiff
^Cbringing down 30664: click
detector "click" terminating. disconnecting from audio engine...
pulse audio context terminated!!!
"click" brought down: exit code 0
```