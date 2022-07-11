### ALU Circuit (`src/alu.circ`)
This ALU is implememted to do 13 operations determined by operator S, with two input X/Y, it can produce result according to the operator S and emit signed and unsigned overflow/Equal signals.
The detailed circuit diagram is as below:

<img src="https://cloud.githubusercontent.com/assets/10323518/24080236/d172a820-0cd5-11e7-812c-e60f21efe0e0.png" alt="alu" width="70%">

#### Adder Circuit with Overflow Detection

<img src="https://cloud.githubusercontent.com/assets/10323518/24080237/d19ac71a-0cd5-11e7-8197-2de472d63d7c.png" alt="adder_circuit" width="70%">
  
### Register File (`src/regfile.circ`)
This regfile is implemented to simulate the 32 registers running in the MIPS CPU, with the signals passed to it, it can store data into register according to the given register number, and it can directly load up to two register's data to the port.
#### Overview
<img src="https://cloud.githubusercontent.com/assets/10323518/24080241/d1bdb4be-0cd5-11e7-9aa7-e64e94d401a0.png" alt="regfile" width="70%">