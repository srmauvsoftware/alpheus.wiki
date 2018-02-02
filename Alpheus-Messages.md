Alpheus Custom messages used by Alpheus nodes to communicate.

1. headingPID
```
float32 hKp  // proportional coefficient for heading control
float32 hKi  // integral coefficient for heading control
float32 hKd  // derivative coefficient for heading control
```
2. pressurePID
```
float32 pKp  // proportional coefficient for pressure control
float32 pKi  // integral coefficient for pressure control
float32 pKd  // derivative coefficient for pressure control
```

3. offsetData
```
float32 offsetX // offset for X-coordinate
float32 offsetY // offset for Y-coordinate
```

4. Pressure
```
float32 pressure // Pressure Data from pressure sensor.
```
5. Thruster
```
uint16 speedfwd1  
uint16 speedfwd2
uint16 speedup1
uint16 speedup2
uint16 speedup3
uint16 speedup4
uint16 speeddir1
uint16 speeddir2
```

