# Code agreements

## Variable names

### Thermal properties

- `p` - pressure [Pa]
- `h` - enthalpy [J/kg]
- `T` - temperature [T]
- `s` - entropy [J/(kg*K)]
- `rho` - density [kg/m^3]
- `V` - volume [m^3]
- `m` - mass [kg]
- `f` - mass flow [kg/s]
- `cp` - isobaric heat capacity [J/kg]
- `x` - quality (percentage of the liquid at a two-phase state), `0 <= x <= 1`


### Heat exchanger parameters

Total heat-exchange coefficient (UA): **describe it here**

Total heat exchanger length (L): **describe it here**

### Flow conditions

For gases, it is easy to describe a current thermal state of the fluid using pressure and temperature. In our case, we are dealing with two-phase flows, so we are going to use pressure and enthalpy as a base fluid state parameters. When the temperature and quality of the flow is specified, the first step is to convert that to pressure-enthalpy coordinates.