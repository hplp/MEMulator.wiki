Module Bank is implemented in Bank.sv

This Bank module models the basics in terms of structure and data storage of a memory Bank.

parameter _DEVICE_WIDTH_ corresponds with the width of the memory Chip, Bank Group, Bank and sets the number of bits addressed by one row-column address location

parameter _COLWIDTH_ determines the number of columns in one row

parameter _CHWIDTH_ determines the number of full rows to be modeled. The number of full rows modeled will be much smaller than the real number of rows because of the limited BRAM available on the FPGA chip. The small number of full rows modeled are then mapped to any rows in use.

Waveform:
![](https://github.com/hplp/MEMulator/blob/main/SysVerilog_Model/WaveformSnips/wtestbnch_Bank.png)
