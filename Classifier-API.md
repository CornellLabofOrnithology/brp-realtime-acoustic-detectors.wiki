# Definitions
Because classification is really a subset of detection, so is the API. There is only one additional function. Classifiers use parameter_initialize() and state_initialize(), but must define a classify() function instead of a detect() function.


# Functions

```C
float classify(sample_t * buf, int nbuf, int rate, void * parameters, void * state, char ** data, char *** labels);
```

### Description
The main classification callback, called once per detected event. Receives a single block of samples, along with parameters and state, and makes a determination of the class of sound present in the data.

### Input
`buf` – a block of data, typically N samples long, as directed by sound_setup.

`nbuf` – the number of samples per block. This should be the same as N.

`parameters` – a pointer to the parameters object returned by parameter_initialize

`state` – a pointer to the object returned by state_initialize

### Output
The return value of classify() is the classification score, which should be a floating point number between 0.0 and 1.0. This score will override the score set by the detector.

`data` – a pointer to a string, to be allocated and populated by the classify() function,to store training or debugging data, etc. It is valid to set *data to NULL.

`labels` – a pointer to a NULL-terminated string list, to be allocated and populated by the classify() function. In a typical case, only one label would be defined, so the list would have two char * values, a string containing the class label, and a NULL pointer.