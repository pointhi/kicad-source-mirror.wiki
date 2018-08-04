## Issue to solve: undefined symbol: init_pcbnew

``` python
>>> import pcbnew
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "/usr/lib/python3.6/site-packages/pcbnew.py", line 38, in <module>
    import _pcbnew
ImportError: /usr/lib/python3.6/site-packages/_pcbnew.so: undefined symbol: init_pcbnew
```

Our Python 3 ```_pcbnew.so```:
```bash
$ readelf -s /usr/lib/python3.6/site-packages/_pcbnew.so | grep init_pcbnew
   Num:    Value          Size Type    Bind   Vis      Ndx Name
   867: 0000000000000000     0 NOTYPE  GLOBAL DEFAULT  UND init_pcbnew
 98818: 0000000000000000     0 NOTYPE  GLOBAL DEFAULT  UND init_pcbnew
```

The old Python 2 ```_pcbnew.so```:
```bash
$ readelf -s /usr/lib/python2.7/site-packages/_pcbnew.so | grep init_pcbnew
   Num:    Value          Size Type    Bind   Vis      Ndx Name
  2885: 0000000000804030 27094 FUNC    GLOBAL DEFAULT   12 init_pcbnew
 98825: 0000000000804030 27094 FUNC    GLOBAL DEFAULT   12 init_pcbnew
```

finding the init code
```bash
grep -R init_pcbnew ./
./pcbnew/swig/python_scripting.cpp:extern "C" PyObject* init_pcbnew( void );
./pcbnew/swig/python_scripting.cpp:extern "C" void init_pcbnew( void );
./pcbnew/swig/python_scripting.cpp:    swigAddModule( "_pcbnew", init_pcbnew );
./build/pcbnew/pcbnew_wrap.cxx:#  define SWIG_init    init_pcbnew
```