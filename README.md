# DDR3 AXI Controller

A simplified SystemVerilog memory controller interfacing an AXI4-Lite slave to a DDR3 PHY.

## Features
- AXI4-Lite slave interface
- Basic DDR3 command generation (RAS/CAS/WE)
- State machine for read/write transactions

## Note
This is a simplified educational implementation. Production DDR3 controllers require complex timing, refresh logic, and calibration.
