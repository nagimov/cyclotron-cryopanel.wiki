2016-09-07
==========
- [X] saturation curve
- [X] implicit solver - use `ode15i` or finite difference method

2016-09-08
==========
- [X] play with time step, tolerances, iteration, etc
- [X] change `stage` to `slicing` or smth that like, 
- [X] use more slices
- [X] pull initial data to separate variables (eliminate penalties, e.g. static columns)
- [ ] find the function in refprop that determines quality of stream

_function not yet found - nothing in the help file or on the web_

2016-09-26
==========
- [ ] refprop wrapper
- [ ] COBYLA solver
- [ ] Better methods for dU/dt
- [ ] Works towards everything in terms of P-H 

## ideas for future thinking & research
- use explicit equations of state (e.g. PRSV) instead of REFPROP
- try different solvers instead of standard `fsolve`

_could try `fminsearch`, `fmincon` _