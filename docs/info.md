<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project is a 1-bit full adder made from combinational logic (2 XOR gates, 2 AND gates and 1 OR gate). It adds three 1-bit inputs: A (ui[0]), B (ui[1]) and Carry-in (ui[2]). The first XOR gate gives A XOR B, and the second XOR gate combines that with Carry-in to give Sum = A XOR B XOR Cin on uo[2]. The two AND gates give A AND B and (A XOR B) AND Cin, and the OR gate combines them to give Carry-out on uo[3]. The carry-out can be connected to the carry-in of another full adder to add multi-bit numbers.

## How to test

Start the simulation and use DIP switches 1, 2 and 3 to set A, B and Carry-in. The red LED shows Sum and the green LED shows Carry-out. Step through all 8 input combinations and compare with the truth table: for example A=1, B=0, Cin=1 gives Sum=0 and Carry-out=1, and A=1, B=1, Cin=1 gives Sum=1 and Carry-out=1.

## External hardware

Three switches for the A, B and Carry-in inputs and two LEDs for the Sum and Carry-out outputs.
