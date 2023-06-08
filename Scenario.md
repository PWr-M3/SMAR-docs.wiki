# Scenario
Scenario describes how the measurement will be done, what devices it will use, and how to process the data

## Script
Script describes the behavior of the measurement. It is written in Python. For example:
```python
current = defineParam("current")

for voltage in linear_sweep(min=0, max=100, step=1):
  cathode_PSU[0].voltage.set(voltage)            # Voltage is set instantaneously 
  current = multimeter_2.voltage.measure() / 100 # Measurement is done instantaneously
  save_all()                                     # All parameter values are saved
```

```python
custom = defineParam("custom")
for voltage_1 in linear_sweep(min=0, max=100, step=1):
  for voltage_2 in linear_sweep(min=0, max=100, step=1):
    psu[0].voltage = voltage_1                      # nothing happens yet
    psu[1].voltage = voltage_2                      # nothing happens yet
    set_all()                                       # both voltages are set now
    measure_all()                                   # all read-only parameters are measured now
    custom = multimeter_0.voltage * psu[1].current
    save_all()                                      # All parameter values are saved
```

### Available commands
Main task of the scenario script is to manipulate the parameters. It can `set`, `measure` and `save` them.
Setting means that the value will be sent to the device.
Measuring means that the value will be read from the device.
Saving means that current value stored in runner will be saved and sent to GUI.
Runner stores a local value for each parameter, and only when set(), measure() are called, communication with the device takes place.
So, to set, measure and save, one can:
```python
device_name.parameter_name.set(value)
measured = device_name.parameter_name.measure()
device_name.parameter_name.save()
```
Or:
```python
measured = defineParam("measured")

device_name.parameter_name = value
device_name.parameter_name.set()
device_name.parameter_name.measure()
measured = device_name.parameter_name
measured.save()
```
For synchronization, there are `measure(params...)`, `set(params...)` and `save(params...)` methods provided, as well as `measure_all()`, `set_all()` and `save_all()`