Notes on creating a device timing model

Fanout effect timing info. IIRC I saw about 20% variation across things

# Node

A few interesting comparisons
* SPEED_CLASS difference
  * NAME:INT_L_X0Y199/SW2BEG0 NUM_WIRES:6 SPEED_CLASS:110
  * NAME:INT_R_X1Y199/SW2BEG0 NUM_WIRES:3 SPEED_CLASS:160
  * NUM_WIRES different L vs R
* SPEED_CLASS difference
  * NAME:INT_L_X0Y199/WW2BEG1 NUM_WIRES:6 SPEED_CLASS:132
  * NAME:INT_L_X32Y194/WW2BEG1 NUM_WIRES:6 SPEED_CLASS:911
  * Everything else the same
* IS_PIN differences
* IS_INPUT_PIN differences
* PIN_WIRE differences
  * NAME:CLBLM_R_X3Y199/CLBLM_M_COUT_N NUM_WIRES:1 IS_PIN:0 SPEED_CLASS:333
  * NAME:CLBLM_R_X15Y195/CLBLM_M_COUT_N NUM_WIRES:2 IS_PIN:1 SPEED_CLASS:1098

