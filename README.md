# Traffic Light Controller (FSM)

This project implements a simple **Traffic Light Controller** using Verilog FSM.  
It cycles through **Red → Green → Yellow** states with synchronous transitions and asynchronous reset.  
A testbench verifies correct sequence and outputs using waveform simulation.  
The RTL schematic clearly shows state machine operation.

## Files
- `tr_light_2.v` : Verilog RTL design  
- `tr_light_2_tb.v` : Testbench for verification  
- Waveform screenshots included in project report

## Features
- FSM with 3 states (Red, Green, Yellow)  
- Asynchronous reset support  
- Synthesizable design  
- Verified in simulation  
