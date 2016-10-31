## Available commands
`help`
* Displays all available commands.

`devices`
* Displays device configuration.

`config_devices -d <drain_pos> -g <gate_pos> -s <source_pos> -vdd <vdd_signal> -gnd <gnd_signal> -n <nfet_label> -p <pfet_label>`
* Configure devices for a given technology.
* Defaults: -d 1 -g 2 -s 3 -vdd vdd -gnd gnd -n nmos -p pmos

`set_library_name <library_name>`
* Sets the library name.

`library_name`
* Displays library name.

`print_library`
* Displays all library configurations.

`add_slope <vector_name> <vector_values>`
* Adds an input slope vector.

`print_slopes`
* Display all input slope vectors.

`remove_slope <vector_name>`
* Removes an input slope vector.

`add_load <vector_name> <vector_values>`
* Adds an output load vector.

`print_loads`
* Displays all output load vectors.

`remove_load`
* Removes a output load vector

`add_cell -n <cell_name> -i <input_pins> -o <output_pins> -f <function>`
* Adds a cell to the library.

`print_cells`
* Displays all cells.

`add_schematic <schematic(s)_path(s)>`
* Adds a SPICE schematic file.

`print_schematics`
* Displays all schematics.

`remove_cells`
* Removes cell from library.

`add_model_table <model_name> <slope_vector_name> <load_vector_name>`
* Adds a model table. This command will combine an input slope vector with an outpout load vector during the characterization process.

`print_model_table`
* Displays all model tables.

`print_config`
* Prints environment configuration.

`set_process [wc|typ|bc]`
* Sets the process corner.

`set_models <path_to_file>`
* Sets the SPICE technology model files. Usually this file contains information of transistors and other electrical components that might be present in schematic files.

`set_vh <value>`
* Sets the logic high voltage margin. Technology libraries usually define this value as VDD*0.9 (90%).

`set_vl <value>`
* Sets the logic low voltage margin. Technology libraries usually define this value as VDD*0.1 (10%).

`set_vhtl <value>`
* Sets the falling transition (high-to-low) threshold voltage value. Technology libraries usually define this value as VDD*0.6 (60%) or VDD*0.5 (50%).  

`set_vlth <value>`
* Sets the rising transition (low-to-high) threshold voltage value. Technology libraries usually define this value as VDD*0.6 (40%) or VDD*0.5 (50%).

`set_start_time <value>`
* Sets simulation start time.

`set_sim_time <value>`
* Sets simulation total time.

`set_sim_step <value>`
* Sets simulation time step.

`set_load_unit <label>`
* Sets global load unit.

`set_time_unit <label>`
* Sets global time unit.

`set_resistance_unit <label>`
* Sets global resistance unit.

`set_voltage <value>`
* Sets operational supply voltage.

`set_vdd <label>`
* Sets power source label.

`set_gnd <label>`
* Sets ground label.

`set_temp <value>`
* Sets temperature.

`set_max_tran <value>`
* Sets maximun transition of the library.

`characterize_library`
* Characterize library.

`export_library <filename>`
* Export library using the Liberty Format. 

`exit`
* Exit LiChEn's internal shell.

**NOTE:** LiChEn also supports standard UNIX commands such as **ls** and **pwd**.