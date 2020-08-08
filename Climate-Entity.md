## yaml file structure
dumbIR uses yaml as configuration/definition file, and it consists of four parts at least: `temperature`, `fan_modes`, `operations`, and `commands`.  Optionally, we can add `swing_modes`.
### temperature
It defines minimum and maximum temperature along with precision.  If precision is omitted, precision of `1` will be used. 
```
temperature:
  min_temp: 18
  max_temp: 30
  precision: .5   # if omitted, 1 is used by default.
```
### fan modes
List of fan modes.
```
fan_modes:
  - Auto
  - Night
  - Low
  - Medium
  - High
```
### swing modes(optional)
Swing mode is an optional section.
```
swing_modes:
  - Swing
  - High
  - Medium
  - Low
```
### operations
The operations section has the list of operations. 
```
operations:
  - Cool
  - Heat
```
In case an operation has its own temperature range, fan modes, and/or swing modes, we can simply add it.
```
operations:
  - Cool
  - Heat:
      min_temp: 14
      max_temp: 30
      swing_modes:
        - High
        - Low
  - Dry:
      min_temp: -2
      max_temp: +2
      fan_modes:
        - Auto
```
In the example above, `Dry` operation displays only one `fan_modes` of `Auto`, and `Heat` operation does two `swing_modes` of `High` and `Low`.

### commands
This section is a collection of IR codes.  Two possible structures are shown below. Please note that these are pseudo yaml file.
1. Without Swing mode
   ```
   commands:
     <one of operations>:
       <one of fan modes>:
         <one of temperatures>: <a relevant IR code>
     ...
     power:
       command_off: <ir code for off>
       command_idle: <ir code for idle>
   ````
1. With Swing mode
   ```
   commands:
     <one of operations>:
       <one of fan modes>:
         <one of swing modes>:
           <one of temperatures>: <a relevant IR code>
     ...
     power:
       command_off: <ir code for off>
       command_idle: <ir code for idle>
   ````