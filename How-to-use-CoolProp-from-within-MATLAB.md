Intro
=====

CoolProp is a thermophysical property database and wrappers for a selection of programming environments. It offers similar functionality to REFPROP, but CoolProp is open-source and free.

Full instructions page: http://www.coolprop.org/coolprop/wrappers/MATLAB/index.html#matlab

MATLAB Wrapper (easy syntax, slow)
==================================

Getting files
-------------

* download the content of `MATLAB` folder from SourceForge https://sourceforge.net/projects/coolprop/files/CoolProp/6.0.0/MATLAB/ to the CoolProp library folder, e.g. `D:\CoolProp_wrapper\`

* extract `+CoolProp.7z` archive to `+CoolProp` folder inside of the the same folder, e.g. `D:\CoolProp_wrapper\+CoolProp\`

* the final files layout should look as follows:
```
D:\CoolProp_wrapper
 |- SwigRef.m
 |- CoolPropsetup.m
 |- CoolPropMATLAB_wrap.mexw64
 |- +CoolProp
    |- AbstractState.m
    |- DmassHmass_INPUTS.m
    |- ...
```

Usage example
-------------

* the library path must be included to MATLAB files using `addpath` command as follow:
`addpath('D:\CoolProp_wrapper\')`

* so the MWE of CoolProp usage would look as follows:
```
addpath('D:\CoolProp_wrapper\')
CoolProp.PropsSI('T','P',101325,'Q',0,'Water')
```

