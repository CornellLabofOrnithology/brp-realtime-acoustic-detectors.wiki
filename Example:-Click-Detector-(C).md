# Tutorial: Building a Detector

Okay, we've got an API. Now, let's do something with it.

For the sake of simplicity, let's assume that we're interested in detecting wide-band clicks – claps, snaps, crackles, pops, pretty much any impulsive sound. Now, there are lots of ways of going about this, but to eliminate as many complexities as possible, let's do it by measuring the ratio of signal energy before, during, and after a short window of time, say 100 milliseconds. A click ought to be detected if the average signal power during the window is substantially greater than the average power outside of it.

This seems like a pretty straight-forward concept. Let's see if we can build a click detector.

### Getting Set

First things first, you'll need a suitable development environment. Any computer with a reasonably recent Linux distribution will work just fine, but I'll assume you're using Ubuntu, because it's ubiquitous and beginner-friendly. You could follow these steps on a Raspberry pi as well, although some steps might be a bit sluggish.

Anyway, you'll definitely need the package built-essential. That includes the GNU compiler collection, GCC, which lets us compile C and C++ code into binary form, as well as make and other build tools. I'll also assume you already have RADd installed.

```bash
> sudo apt-get install build-essential
```

Let's also create a new directory in your home directory called "detectors".
```bash
> cd
> mkdir -p detectors/click
> cd detectors/click
```

### Creating Something

Now let's start building a detector! Create a new file called detect.c using your favorite text editor. There are plenty of nice editors available for Ubuntu. I like to use Geany for most things, but you can use nano, vi, or anything else. If you want to skip ahead, you can just download the example at this point, compile it and run it, but if you want to understand how it works, stick with it...

Recall our detect() function signature:

```C
int detect(event_t * events, sample_t * buf, int nbuf, void * parameters, void * state, sound_setup * setup, struct timeval time);
```

Every time `detect()` is called, `buf` contains a new set of samples, arranged from oldest to newest. i.e. `buf[0]` is the oldest sample, and `buf[nbuf-1]` is the newest.

We want to maintain a set of moving averages, for the signal power before, during, and after our window. Instantaneous signal power can be estimated as the square of each sample, so as a first step, we basically want to loop through samples in order and compute the power. Take a deep breath, we're going to create a complete "detector" in about 30 lines of C. So far, our detector plugin looks like this:

```C
#include <stdio.h>
#include <stdlib.h>
#include <detect.h> /* for sample_t, event_t, etc. */

int detect(event_t * events, sample_t * buf, int nbuf,
    void * parameters, void * state, sound_setup * setup,
    struct timeval time)
{
    int n_events = 0;
    int k; float power;

    // oldest to newest, compute power
    for (k = 0; k < nbuf; k++)
    {
        power = (float) buf[k] * (float) buf[k];
    }

    fprintf(stderr, "detect!\n");
    return n_events;
}

sound_setup * setup(void * parameters)
{
    static sound_setup setup;
    setup.rate = 48000;
    setup.N = 8192;
    return &setup;
}
```

We've got a `detect()` function that computes the instantaneous power in each sample, and a sound_setup function to define our desired sample rate and buffer size. Now, we can compile and run this "detector". It won't return any events, of course, but it will show us that we're on the right track if it is loaded successfully. Note the `fprintf()`...

We can compile with gcc as follows:

```bash
> gcc -o click.so detect.c -fPIC -shared
```

The -fPIC -shared flags indicate that we're building a shared library, which is how we make detectors as loadable plugins. This is done via the dlopen() family of calls, if you're interested in learning more.

Let's configure RADd. Create a file in the same directory called click.conf that looks like this:

```
detector_path /home/<your_username>/detectors/click
classifier_path /home/<your_username/classifiers/click
store_path /home/<your_username>/detectors/click/out/
detector click
store_thresh 0.0
clip_thresh 0.0
event_write_period 1
clip_pad 0.5
```

We can then run our new "detector" as follows:

```bash
> run_detect -d -a pulse -f click.conf
```

Hit ctrl-C to stop. You'll see something like this:

```
creating detector "click" ...
creating classifier "click" ...
couldn't open classifier "click": /home/pi/classifiers/click/click.so: cannot open shared object file: No such file or directory
couldn't create classifier "click".
audio driver: pulse ((null))
creating pulse driver
starting pulse audio driver...
detector initialized and running.
authorizing...
setting name...
context ready!
detect!
detect!
detect!
detect!
detect!
^Cbringing down 18662: click
detector "click" terminating. disconnecting from audio engine...
pulse audio context terminated!!!
"click" brought down: exit code 0
```

So run_detect is calling our detect function as new data comes in. Great!


### Computing a Score

For the sake of efficiency, let's use a set of circular buffers to store power samples and compute averages.

A circular buffer is a contiguous region of memory with a set of index pointers that move around it as time advances. In our case, it turns out that we really only need to keep two indexes – the current one, to insert new data, and the oldest one, holding the sample about to fall out of the moving average.

We will need a buffer that we can access every time `detect()` is called, let's call it "during", and allocate it as part of our detector state, and we will also need a variable to store the moving average itself. Now, we know that to compute an average, we take a sum and divide by the number of elements, but in this case, let's just worry about the sum. We'll need a variable that maintains its value between `detect()` calls to act as an accumulator for the moving average. Let's call it d_sum. We'll also need a buffer index that maintains its value, let's just call it ix. We also need to store the size of the buffer. Call it n.

```C
typedef struct state_s {
    float * during;
    float d_sum;
    int ix, n;
} state_t;
```

Now, let's build our `state_initialize()` function. Since we don't have any parameters yet, just set the click width to be 1000 samples. 

```C
void * state_initialize(void * parameters)
{
    state_t * s = calloc(1, sizeof(state_t));
    s->n = 1000;
    s->before = calloc(s->n, sizeof(float));
    s->ix = 0;
    return s;
}
```

Okay, so now we have some memory and persistent variables allocated in our state object to use in the detect function. Let's put together our circular buffer and moving average.

For each new power sample, we want to store it in the buffer, and increment the buffer index by 1. When the buffer index hits the end, we want it to wrap back around to 0. We can also see that the oldest sample in the buffer is at the index right after the current index. Since we need to increment the index, and use the value at the incremented index, let's compute the new one, called ixp1. Note that since this is calculated once for every sample, we need not store it in our state object.

```C
int ixp1;
if (s->ix == s->n-1)
{
   ixp1 = 0;
}
else
{
    ixpl = s->ix + 1;
}
```

Or, in authentic C style:
```C
int ixp1 = (s->ix == (s->n-1)) ? 0 : s->ix+1;
```

So we need to insert the latest sample into the buffer at s->ix. We will also add it to our sum accumulator. When every sample reaches the end of the buffer, we subtract it back from the moving sum:

```C
state_t * s = state;
parameters_t * p = parameters;
int ixp1;

// oldest to newest
for (k = 0; k < nbuf; k++)
{
    power = (float) buf[k] * (float) buf[k];
    ixp1 = (s->ix == (s->n-1)) ? 0 : s->ix+1;
    
    s->during[s->ix] = power; // insert new sample
    s->d_sum += (s->during[s->ix] – s->during[ixp1]); // update moving sum
    s->ix = ixp1;
}
```

We are now computing a running sum of sample power during a 1000-sample window. Yay! But, we need two more windows, one before, and one after the "during" window. Let's add two more buffers to our state object, and two more accumulators. If we keep them the same size as the “during” buffer, we can use the same index for all three, and save ourselves some work.

```C
void * state_initialize(void * parameters)
{
    state_t * s = calloc(1, sizeof(state_t));
    s->n = 1000;

    s->before = calloc(s->n, sizeof(float));
    s->during = calloc(s->n, sizeof(float));
    s->after = calloc(s->n, sizeof(float));

    s->b_sum = 0;
    s->d_sum = 0;
    s->a_sum = 0;

    s->ix = 0;
    return s;
}
```

Not much needs to be added to `detect()` to get the three moving sums, we can chain the buffers together such that the oldest sample of each gets fed into the beginning of the next. Also, we can now compute our average power ratio, which we'll call score, since it's the value that we'll be using to determine whether to return an event. Note that we never had to divide by n, since all buffers are the same length, and we only care about the ratio of energy in and outside our central window.

```C
// oldest to newest
for (k = 0; k < nbuf; k++)
{
    power = (float) buf[k] * (float) buf[k];
    ixp1 = (s->ix == (s->n-1)) ? 0 : s->ix+1;
    s->before[s->ix] = power; // insert new samples
    s->during[s->ix] = s->before[ixp1];
    s->after[s->ix] = s->during[ixp1];

    s->b_sum += (s->before[s->ix] – s->before[ixp1]); // update MSs
    s->d_sum += (s->during[s->ix] – s->during[ixp1]);
    s->a_sum += (s->after[s->ix] – s->after[ixp1]);

    s->ix = ixp1;
    float score = 2.0 * s->d_sum / (s->b_sum + s->a_sum);
}
```

We're getting pretty close. We have a continuously updating value of a score – if we separate regions of time that have high scores, we can return those as events.

It would be tempting to simply apply a threshold to score and return an event for each score sample that exceeds that threshold, but careful consideration will show that this is probably not the best idea. If the average power ratio won't change very much from sample to sample, so if it goes above the threshold, it will probably stay there for some amount of time, before dropping back down, and we will return many detections for each actual event.

While we're thinking about how to deal with that problem, this is a good time to add our first parameter, because we will probably want to be able to set the threshold. We'll also, incidentally, probably want to set s->n, and set our sample rate. While we're at it, compute the width in samples from a specified width in seconds.

```C
void * parameter_initialize(char * config_file)
{
    static parameters_t parameters;
    parameters.thresh = 5.0;
    parameters.rate = 48000;
    parameters.width = 4800;

    float width;
    FILE * fp = fopen(config_file, "r");
    
    if (fp)
    {
        int n = fscanf(fp, "%d %f %f", &parameters.rate, &width, &parameters.thresh);
        if (n != 3)
        fprintf(stderr, "couldn't read config file\n");
        fclose(fp);

       // compute samples from seconds
      parameters.width = (int) ((float) parameters.rate * width);
    }
    return &parameters;
}
```

In the interest of space and simplicity, we used some C standard I/O functions to read a "config file", containing three space-separated values on one line. Of course, in a "real" system, you might want to use some kind of config file library or other mechanism that allows comments, does error checking, etc., but this will work for our purposes. Note that we set some default values, and overwrite them with whatever's in the file.

Note: In this case, unlike our `state_initialize()`, we use a static parameters object, and return a pointer to it. You can do this either way, it's not important. Let's update `state_initialize()` and `sound_setup()` to use our parameters:

```C
void * state_initialize(void * parameters)
{
    parameters_t * p = parameters;
    state_t * s = calloc(1, sizeof(state_t));

    s->n = p->width;
    s->before = calloc(s->n, sizeof(float));
    s->during = calloc(s->n, sizeof(float));
    s->after = calloc(s->n, sizeof(float));

    s->b_sum = 0; s->d_sum = 0; s->a_sum = 0;
    s->ix = 0;

    return s;
}

sound_setup * setup(void * parameters)
{

    static sound_setup setup;
    parameters_t * p = parameters;
    setup.rate = p->rate;
    setup.N = 8192;
    return &setup;
}
```

Great. Now, back to `detect()`. We wanted to pick peaks in the score function. There are a lot of ways to do this, but for now, let's do it this way: we'll keep track of the "state" of the score, if it's above threshold, we'll keep track of the position and value of its maximum until it falls below threshold again, and return an event for that maximum. Let's add a state variable to our state object called count. It will be used to keep track of the length of above-threshold segments. We'll also need a max, max_ix, and to store the max and position of the max during the peak. Using these new state variables, let's implement a peak finder in our main detection loop. We increment count as long as the score is above threshold, and keep track of the maximum score and position. When we drop back below threshold, output an event.

```C
if (score > p->thresh)
{
    if (s->count++ == 0)
    {
        s->max = score; s->max_ix = 0;
    }
    else if (score > s->max)
    {
        s->max = score; s->max_ix = s->count;
    }
    continue;
}

if (s->count == 0)
    continue;

s->count = 0;
```

Any time the score is below threshold and the count variable was non-zero, we know we have an event, so let's write its information into the output array. We'll need a variable to count the number of events. Let's call it n_events.

```C
printf("detected something with score %f\n", s->max);
events[n_events].t_in = k - s->max_ix - p->width * 2;
events[n_events].t_dt = p->width;
events[n_events].f_lo = 0.0;
events[n_events].f_df = (float) p->rate / 2.0;
events[n_events].score = s->max;
events[n_events].data = NULL; /* no data to return */
n_events++;
```

Et voila! we have a basic click detector. If you have a microphone plugged in, you can test it by snapping or clapping at it, or making "psst" sounds with your mouth. You can fiddle with the parameters as well, changing the threshold and the click width to see what works well for which kinds of clicks.

The results will go into the directory you specified in rd.conf as "store_path". If you followed the directions exactly, it will be ./out/. There's a file there called dump.db, and there will be .aiff files for each detection. I often use an audio editor such as audacity to verify clips: