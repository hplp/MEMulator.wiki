This design unit is implemented in Chip.sv

A memory Chip module model that bundles multiple BankGroup modules, which then bundle multiple Bank modules. Notice that the Chip model interface is nothing like the real DRAM Chip interface, which is much narrower, with the addressing logic performed inside the Chip. Doing the addressing logic, the state and time management, and the data synchronization outside the chip is more efficient in terms of resource utilization and allows having the relevant control data all in one place while still achieving the goal of slicing and hierarchically placing the data.

_BGWIDTH_ determines the number of Bank Groups, and a single Bank Group is achieved with `BGWIDTH=1` and `BANKGROUPS=1`

SystemVerilog multi-dimensional arrays allows to easily scale the bundling of inputs.

Waveform
![](https://github.com/hplp/MEMulator/blob/main/SysVerilog_Model/WaveformSnips/wtestbnch_Chip.png)