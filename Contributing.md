# Contributing to pyfst

Contributions to pyfst are welcome!

## Development pipeline

To allow easy installation, the setup.py script does not require Cython and compiles the extension directly from the fst.cpp file.

Additionaly, to get around the lack of templates in Python, the Cython code (\*.{pyx,pxd}) is itself generated from a templated version (\*.tpl) of the code using [mustache](http://mustache.github.com).

The steps to run to produce after modifying the code are:
```bash
cat types.yml fst.pyx.tpl | mustache > fst.pyx
cat types.yml cfst.pxd.tpl | mustache > cfst.pxd
cython --cplus fst.pyx
```

## TODO list

pyfst is not a complete wrapper of the OpenFST API.

On the short term, here are operations which could be added:
- StateMap
- Closure with CLOSURE_PLUS
- Connect
- Decode / Encode
- EpsNormalize
- Push
- RandEquivalent
- RandGen
- Replace
- Reweight
- Synchronize
- Verify

On the long term, it could be useful to support other types of weights/arcs/transducers but this is default because of the lack of templates in Python/Cython.