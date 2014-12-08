# Example, the classifier wrapper for python

This is an interesting example, because in less than 200 lines of code, we can define a simple Python API for classifiers that can be used with RADd.

### Step one: define our parameters and state objects.

```C
#include <string.h>
#include <stdio.h>
#include <stdlib.h>
#include <stdio.h>
#include <math.h>
#include <detect.h>
#include <fpc3.h>
#include <Python.h>
#include <assert.h>

#define NPY_NO_DEPRECATED_API NPY_1_7_API_VERSION
#include <numpy/arrayobject.h>

typedef struct parameters_s {
    char * module_name;
    char * module_path;
} parameters_t;

typedef struct state_s {
    PyObject *pName, *pModule, *pDict, *pFuncInit, *pFuncClassify;
    PyObject *pArgs, *pValue;
} state_t;
```

In this case, our parameters are just the path and filename of the python API gateway module we want to use.

`state_t` is a bit more complicated, it stores a number of python pyObjects, not only to store algorithm memory, but to keep function pointers, etc. that need only be set once.

### Step two: data to python
Next, we define a convenience routine to copy sample data to a python array.

```C
PyObject *makearray(sample_t * data, size_t size) {
    npy_intp dims[1];
    dims[0] = size;
    int k;
    
    PyObject * a = PyArray_SimpleNew(1, dims, NPY_FLOAT);
    float * fdata = PyArray_DATA((PyArrayObject *) a);
    
    assert(fdata);

    for (k = 0; k < size; k++)
    {
        fdata[k] = (float) data[k] / (float) unity();
    }

    return a;
}
```

From here on, we define the API functions themselves. In this case, we actually allow the configuration file to not exist, in which case, we will use a python module called "classify".

```C
void * parameter_initialize(char * config_file)
{
    parameters_t * p = malloc(sizeof(parameters_t));
    int n;
    FILE * fp = fopen(config_file, "r");
    char * cp;

    if (fp)
    {
        p->module_name = calloc(64, sizeof(char));
        n = fread(p->module_name, sizeof(char), 63, fp);
        fclose(fp);

        p->module_name[n-1] = 0;

    }
    else
    {
        p->module_name = strdup("classify");
    }

    p->module_path = strdup(config_file);
    if ((cp = strrchr(p->module_path, '.')) != NULL)
        *cp = 0;

    fprintf(stderr, "module_path = %s\n", p->module_path);
    fprintf(stderr, "module_name = %s\n", p->module_name);
    return p;
}
```

In `state_initialize()` we actually initialize the Python interpreter itself within the RADd process. We then attempt to load the python module described in `parameter_initialize()`, and get function pointers for two python functions "init" and "classify", which will define our Python API. Finally, we actually call “init” and store its return value, which will be the python analog of state_t.

```C
void init_numpy(void)
{
    import_array();
}

void * state_initialize(void * parameters)
{
    state_t * s = malloc(sizeof(state_t));
    parameters_t * p = parameters;
    Py_Initialize();
    init_numpy();

    char * pyargv[1]; pyargv[0] = p->module_name;
    PySys_SetArgv(1,pyargv);

    s->pName = PyString_FromString(p->module_name);
    s->pModule = PyImport_Import(s->pName);

    if (s->pModule == NULL)
    {
        fprintf(stderr, "couldn't load python module \"%s\"!\n", p->module_name);
        PyErr_Print();
        exit(1);
    }

    s->pFuncInit = PyObject_GetAttrString(s->pModule, "init");

    if (!(s->pFuncInit && PyCallable_Check(s->pFuncInit))) {
        fprintf(stderr, "couldn't get init() function from module\n");
        exit(1);
    }

    s->pFuncClassify = PyObject_GetAttrString(s->pModule, "classify");

    if (!(s->pFuncClassify && PyCallable_Check(s->pFuncClassify))) {
        fprintf(stderr, "couldn't get classify() function from module\n");
        exit(1);
    }

    s->pArgs = PyTuple_New(1);
    PyTuple_SetItem(s->pArgs, 0, s->pName);
    
    s->pValue = PyObject_CallObject(s->pFuncInit, s->pArgs);
    return s;
}
```

Finally, in our classify() function, we will define the Python API syntax through our call to the "classify" python function. We allocate a 3-tuple containing our sample data, the sample rate, and whatever the python "init" function returned to us. We demand that “classify” also return a 3-tuple, containing score, data, and a single class label.

```C
float classify(
    sample_t * buf, int nbuf, int rate, void * parameters, void * state, 
    char ** data, char *** labels)
{
    float score = 0;
    
    //parameters_t * p = parameters;
    state_t * s = state;

    PyObject * pydata = makearray(buf, nbuf);
    
    PyObject * poutput = NULL;
    PyObject * prate = PyFloat_FromDouble((double) rate);

    if (!pydata || !prate || !s->pValue)
    {
        exit(1);
    }

    s->pArgs = PyTuple_New(3);

    PyTuple_SetItem(s->pArgs, 0, pydata);
    PyTuple_SetItem(s->pArgs, 1, prate);
    PyTuple_SetItem(s->pArgs, 2, s->pValue);

    poutput = PyObject_CallObject(s->pFuncClassify, s->pArgs);
    Py_DECREF(data);

    if (!poutput)
    {
        fprintf(stderr, "python function failed to give output!\n");
        PyErr_Print(); 
        exit(1);
    }

    if (!PyTuple_Check(poutput))
        fprintf(stderr, "must return a tuple!\n");

    if (PyTuple_Size(poutput) != 3)
    {
        fprintf(stderr, "must return a 3-tuple!\n");
    }

    score = PyFloat_AsDouble(PyTuple_GetItem(poutput, 0));
    *data = strdup(PyString_AsString(PyTuple_GetItem(poutput, 1)));

    *labels = calloc(2, sizeof(char *));
    *labels[0] = strdup(PyString_AsString(PyTuple_GetItem(poutput, 2)));;

    return score;
}
```

Finally, we have a cleanup function, although clearly it is missing some functionality, like stopping and deallocating the Python interpreter. This is bad juju, although it probably won't cause any serious issues, since cleanup() is only called once when the process is being destroyed anyway.

```C
void cleanup(void * parameters, void * state)
{
    parameters_t * p = (parameters_t *) parameters;
    state_t * s = (state_t *) state;

    free(p);
    free(s);
}
```

Finally, here's a listing of a dummy Python “classifier” that will classify every event as “true” with a score of 0.5:

```python
import numpy

stuff = {}

def init(name):
    stuff['score'] = 0.5
    return stuff

def classify(data,rate, stuff):
    out = (stuff['score'], '', 'true')
    return out
```