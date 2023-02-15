# MOTOR SELECTION
|SL.NO|PART|MATERIAL USED|
|-----|----|-------------|
|01|Orbit|Foam sheet|
|02|Gear|Acrylic sheet|
|03|Planet rod|Aluminium|
|04|Planet|PVC|


### TOTAL MASS=mass of(orbits + gear(Outer+Internal) + planet rod + planet + motor rod)

1)Mercury
Orbit(Foam sheet)
### Mass of orbit = D*v
              = 24 kg/m^3*pi(R^2 - r^2)*h
              =6.028*10^-7 kg

### Mass of gear = D*V
             = 1200*pi(R^2 - r^2)*h
             = 0.1429*10^-4 kg

### Mass of internal gear = D*V
                      = 1200*pi(R^2 - r^2)*h
                      = 0.07*10^-4 kg
### Mass of planet = D*V
               = 1.38*4/3*pi*r^3
               = 1.38*4.1866
               = 0.0057 kg
### Mass of planet rod = D*V
                   = 2.7*3.14*R^2*h
                   = 0.04239 kg
### Mass of motor rod = D*V
                  = 2.7*3.14*R^2*h
                  = 0.034 kg
### TOTAL MASS = 0.0821kg

### Torque = Force * Perpendicular distance(d)
Force = M * g
F = 0.0821kg*9.8
F = 0.84 N

Torque = 0.84 * 16cm =13.04 Kg/cm
Motor size = 60 RPM.

## Adaptor selection
For each DC motor current rating = 300 mA
to run our model we need a DC motor,hence the current rating is 300mA.
If we consider factor of safety 1.2,it will be of 720mA at 12V voltage.


