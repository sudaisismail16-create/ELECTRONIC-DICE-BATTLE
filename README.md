Electronic Dice Battle with Latched Results

Project Overview
This repository contains the design and implementation of a synchronous sequential digital circuit that simulates a two-player electronic dice battle game. Built using Logisim-evolution, the system leverages sequential logic elements to capture pseudo-random inputs, preserve state data, and continuously evaluate performance parameters through a combinational hardware matrix.

A complete breakdown of the design architecture, testing criteria, and execution parameters can be referenced in the accompanying file named "DLD final Project Lab.pdf".

---

Developer
Hafiz Sudais Ismail

---

Technical Objectives
The primary architectural objectives of this digital system are to:

1. Generate Pseudo-Random Signals: Produce independent 3-bit pseudo-random values representing independent dice outcomes.
2. Synchronous State Retention: Utilize hardware registers to latch and preserve data configurations once execution triggers are released.
3. Data Reformatting: Integrate data bit extenders to normalize 3-bit register values into 4-bit bus lines compatible with standard display interfaces.
4. Combinational Evaluation: Deploy a 3-bit magnitude comparator to dynamically process active states and drive dedicated output indicators.
5. System Initialization: Maintain an active-high clearing network to reset memory banks and initialize standard system states.

---

Circuit Architecture and Component Inventory

The structural composition of the system involves both combinational and sequential sub-components distributed as follows:

Clock Signal (Quantity: 1): Provides synchronous clock edges to regulate register updates and state transitions.
Random Generator (Quantity: 1): Produces the raw 3-bit pseudo-random values used to determine dice attributes.
Multiplexer (Quantity: 1): Manages input selection pathways into the storage elements for debugging or testing control.
Registers (P1_DICE / P2_DICE) (Quantity: 2): Serves as the primary sequential memory block to hold independent player data.
3-Bit Comparator (Quantity: 1): Continuously evaluates the status equations (A is greater than B, A is less than B, A equals B).
Bit Extender (Quantity: 2): Converts data width from 3-bit outputs to 4-bit display inputs.
Hex Digit Display (Quantity: 2): Visually renders numerical outcomes for Player 1 and Player 2.
LED Indicators (Quantity: 3): Asserts active-high visual outputs representing specific outcomes: Victory 1, Victory 2, or a Draw.

---

Operational Theory and State Behavior

The system transitions through defined behavioral modes governed by user inputs and clock edges:

Inert State (P1_ROLL = 0, P2_ROLL = 0): The system maintains state stability. Clock cycles continue, but low write-enable lines lock the existing data configurations within the registers.
Player 1 Roll (P1_ROLL = 1, P2_ROLL = 0): The write-enable gate for the Player 1 register opens, latching a new value from the pseudo-random source on the next rising clock edge.
Player 2 Roll (P1_ROLL = 0, P2_ROLL = 1): The Player 2 register undergoes an independent write operation, sampling and storing a distinct data state on the subsequent clock trigger.
Evaluation Matrix: Once input flags return to baseline, the digital comparator evaluates the latched variables asynchronously, illuminating the exact outcome channel (P1_WINS, P2_WINS, or DRAW).

---

Execution Instructions

To execute and verify the digital simulation framework:

1. Ensure Logisim-evolution is properly installed within your local environment.
2. Open the source circuit file (.circ) within the simulator window.
3. Navigate to the top menu and select Simulate -> Ticks Enabled to engage the system clock.
4. Use the cursor tool to toggle the P1_ROLL and P2_ROLL interactive components to generate dice data.
5. Trigger the RESET channel to verify the hardware-clearing path and re-initialize the baseline states.
