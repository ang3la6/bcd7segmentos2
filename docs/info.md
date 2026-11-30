<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project is a BCD (Binary-Coded Decimal) to 7-segment display decoder circuit. It converts a 4-bit binary input into the corresponding decimal digit (0–9) and displays it on a 7-segment display.

The circuit uses logic gates to decode the binary input and activate the appropriate segments (A, B, C, D, E, F, and G) to form the corresponding number. Each input combination represents a decimal digit, and the output signals determine which segments turn on or off.

The circuit can display decimal numbers from 0 to 9. Invalid BCD inputs (10–15) are not used for normal decimal representation.


## How to test

To test the circuit, connect the 4-bit BCD inputs and apply binary combinations from 0000 to 1001. Verify that the 7-segment display shows the correct decimal digit for each input.

Test each input combination from 0 to 9 and check that the correct segments light up. Make sure the displayed digits match the expected decimal values and that the circuit operates correctly without errors.

If the circuit uses switches, change the switches one at a time or use different combinations to test all possible valid BCD inputs.

## External hardware

- 7-segment display
- Logic gates (AND, OR, NOT, or other gates, depending on the circuit design)
- 4 input switches (for the BCD inputs)
- Connecting wires
- Breadboard (if applicable)
- Power supply
- Resistors (if required to limit current through the display segments)
