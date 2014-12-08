# Definitions

First, we must define an "event". A detector really should only care about relative time offset to the current block of samples. The basic five elements of an event are time/duration (t_in, t_dt), and frequency/bandwidth (f_lo, f_df), and some kind of score. In addition, it is helpful for debugging, or for labeling, etc., to store some additional data along with each event. 

Here is the definition of an event as it appears in the file detect.h:

```C
typedef int offset_t; // in samples
typedef float freq_t; // in Hz
typedef float score_t; // between 0.0

typedef struct {
    offset_t t_in;
    offset_t t_dt;
    freq_t f_lo;
    freq_t f_df;
    score_t score;
    void * data;
    void * rd_info;
} event_t;
```

`rd_info` is used by RADd and the developer need not worry about it. In a future version, it will disappear from this definition.

`t_in` and `t_dt` are both defined to have units of samples, rather than seconds, and offset_t is an integer type

`f_lo` and `f_df` are defined in Hz as float.

`score` is also a 32-bit float, expected to be between 0.0 and 1.0.


# Functions

## parameter_initialize
```C
void * parameter_initialize(char * config_file);
```

#### Description
Read parameters from a file, or set defaults.

#### Input
`config_file` – a string containing the path to a configuration file.

#### Output
pointer to an allocated object (typically a struct), or NULL on failure.


## state_initialize
```C
void * state_initialize(void * parameters);
```

#### Description
state_initialize() should for the most part allocate all memory to be used by the detector, and pre-compute any necessary intermediate results (analysis window functions, template spectrograms, etc.)

#### Input
`parameters` – a pointer to the parameters object returned by parameter_initialize

#### Output
pointer to an allocated object (typically a struct), or NULL on failure.


## sound_setup
```C
sound_setup * setup(void * parameters);
```

#### Description
This is a request to the sound engine to receive these settings, and is not guaranteed to succeed. It is the responsibility of the developer to verify that their settings were honored when the detect() callback is called.

#### Input
`parameters` – a pointer to the parameters object returned by parameter_initialize

#### Output
pointer to an allocated or static sound_setup object, defining desired sample rate and block size.

```C
typedef struct {
  int rate;
  int N;
} sound_setup;
```

## detect
```C
int detect(event_t * events, sample_t * buf, int nbuf, void * parameters, void * state, sound_setup * setup, struct timeval time);
typedef int32_t sample_t;
```

#### Description
detect() is the main detection processing callback. detect() will be called in sequence on each new block of data arriving from the audio input device.

#### Input
`buf` – a block of data, typically N samples long, as directed by sound_setup.

`nbuf` - the number of samples per block. This should be the same as N.

`parameters` – a pointer to the parameters object returned by parameter_initialize

`state` – a pointer to the object returned by state_initialize

`setup` – a sound_setup object containing the actual values used by the audio engine.

`time` – the approximate time (as reported by the operating system) when the first sample of this block was received at the audio hardware input. This is purely for reference, the developer need only specify event times in samples relative to the first sample of buf.

#### Output
`events` – this is an “output” parameter. Events is a pointer to an array of objects of type event_t. The time/frequency/score values are written to the k'th event by setting the values of events[k].

The return value of detect() is the number of events being returned in the event array. The developer must not write more than RD_MAX_EVENTS into the event array. Note that this design allows the developer not to have to allocate any memory for events, except for any data returned with each event.


## cleanup
```C
void cleanup(void * parameters, void * state);
```

#### Description
cleanup() allows the developer to free memory allocated during parameter_initialize() and state_initialize()

#### Input
`parameters` – a pointer to the parameters object returned by parameter_initialize

`state` – a pointer to the object returned by state_initialize