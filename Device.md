# Device
Device is a term used for a piece of hardware/software that is connected to the runner using device driver written in Python or Rust.
Each device has following properties that it should describe to the runner:
- kind: a unique descriptor of its type
- class: used to group similar devices together (for example: `Measurement` - multimeter, oscilloscope, `Control` - gui widget, physical switch, ``)
- parameter templates: a list of uniquely named parameters that are used as configuration and measurement data (i.e. in case of multimeter: )
- channels: a list of channels
- supported connection types

## API
Required methods are:
- `describe()` - returns it's kind, class, template, and channel pointers
- `set(name, value)` - sets specified parameter
- `measure(name)` - measures specified parameter
- `initialize()` - tests connection and puts device in known state


# Parameter template
Each parameter template should specify:
- type (int, float, enum, string, array[float], bool)
- default value
- mutability (whether parameter value can be change when running the scenario, if parameter can change template of the device it has to be unmutable)
- write-ability (whether the value is read-only, for example voltage in multimeter is read-only)
- additional info dependent on type (min, max, possible values etc.)

# Channel
Channel can be classified as a subdevice, it has it's parameters, set and measure functions, as well as config template.
## API
- `set(name, value)` - sets specified parameter
- `measure(name)` - measures specified parameter