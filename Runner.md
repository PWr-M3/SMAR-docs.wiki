# Runner
Runner is a piece of software that orchestrates the measurement. It connects to physical (as well as possibly virtual) devices. Runs a scenario script, issues commands to devices based on the scenario and collects the data. It can be run autonomously without the GUI, using pre-configured scenario, but mainly it will be controlled using a web-gui (SMAR-gui) with which it communicates using custom websocket protocol.

## Configuration
First job of the runner is to (in conjunction with GUI) to setup the measurement. It needs to provide list of possible devices, and their templates to gui. Create instances of devices when GUI commands it to. It should also receive all device pre-configuration data from GUI, as well as scenario script. It should also allow to start the scenario.

## Execution
While executing the scenario, it should start interpreting the python scenario script. When script calls for setting parameters, measuring them or saving, it should do so accordingly. All the saved data should be send to GUI.

## Technology
Runner is written using Rust. It's async/threading capabilities will be a huge help with managing multiple devices simultaneously.
However, to support easily adding new devices and writing scenario scripts, it will interface with Python plugins using PyO3 library.