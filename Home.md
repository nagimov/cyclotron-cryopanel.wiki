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
- `q` - quality (percentage of the liquid at a two-phase state), `0 <= x <= 1`

### Indexing streams
- streams are indexed with letters, e.g. `p_a`, `T_b`
- inlets and outlets are indexed with `_in` and `_out`, e.g. `p_a_in`, `T_b_out`

### Heat exchanger parameters

- `HX_UA` - total heat-exchange coefficient (UA): **describe it here**
- `HX_L` - total heat exchanger length (L): **describe it here**

## Calculation of flow conditions

For gases, it is easy to describe a current thermal state of the fluid using pressure and temperature. In our case, we are dealing with two-phase flows, so we are going to use pressure and enthalpy as a base fluid state parameters. When the temperature and quality of the flow is specified, the first step is to convert that to pressure-enthalpy coordinates.