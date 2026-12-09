# Fuji VCCS Remote Manual — Section 15
## Fault-Code Tables: English Translation

**Source:** `VCCS-Remote-Fuji-2007.pdf`  
**Source section:** Section 15, “Fault Codes and Their Meanings”  
**Printed pages:** 15-1–15-6 (PDF pages 358–363)

The original table columns are **category**, **fault code**, **fault description**, **checkpoints**, **corrective action**, and **confirmation after repair**. The tables below preserve the listed code numbers and translate the instructions. Where the source uses one merged cell for several codes, the shared instruction is noted for that code group. A dash means that the source table does not list a separate instruction in that column.

## Common Codes

### Coin mechanism and vending-related codes — printed pages 15-1–15-2

| Code | Fault indicated | Checkpoints | Corrective action | Confirm after repair |
|---|---|---|---|---|
| 10 | Coin mechanism communication error | Check the connectors between the coin mechanism and main box; check for a disconnected connector on the main-box PCB. | Check connector connections; inspect/replace the coin mechanism and, if needed, the main box. | Insert coins of each type and confirm they count correctly and are paid out correctly using the return switch. For codes 10–14, also replenish change and confirm the change-empty lamp responds correctly. |
| 11–14 | ¥10 / ¥50 / ¥100 / ¥500 coin signal stuck ON | Check for a coin jam in the coin selector (coin-validation section). | Inspect/replace the coin selector and coin mechanism. | See shared confirmation for codes 10–14. |
| 15 | Return switch fault (switch remains pressed) | Check whether the return switch is stuck. | Inspect/replace the coin mechanism. | — |
| 16 | Coin payout fault | Check for a coin jam in the payout section. | Remove jammed coins; cycle the machine power OFF and ON; inspect/replace the coin mechanism if needed. | — |
| 17 | Safety-switch fault | Check that the cassette tube is installed correctly. | Install the cassette tube correctly; inspect/replace the coin mechanism if needed. | — |
| 18 | Pulse-switch fault | Check for a coin jam in the payout section. | Remove jammed coins; inspect/replace the coin mechanism if needed. | — |
| 19 | Coin acceptor fault | Check that the coin selector/validator is installed correctly. | Reinstall it correctly; inspect/replace the coin mechanism if needed. | — |
| 20–23 | ¥10 / ¥50 / ¥100 / ¥500 coin-empty switch fault | Check the change-empty sensor. | Inspect/replace the coin mechanism. | — |
| 24 | Cashbox-full signal stuck ON | Check the coins in the cashbox. | Inspect/replace the coin mechanism. | — |
| 25–28 | ¥10 / ¥50 / ¥100 / ¥500 cash/overflow signal stuck ON | Check the coin passage on the cashbox side. | Remove jammed coins; inspect/replace the coin mechanism. | — |
| 30 | Selection relay does not turn ON | Check for a disconnected connector on the relay-box PCB. | Inspect/replace the relay box. | Test-vend from the affected column. |
| 31 | Vend relay does not turn ON | Check for a disconnected connector on the relay-box PCB. | Inspect/replace the relay box. | Test-vend from the affected column. |
| 32 | Vend relay welded / does not turn OFF | Check the condition of the vend relay. | Inspect/replace the relay box. | Test-vend from the affected column. |
| 34 | Selection switch fault | Inspect the selection switch associated with the sold-out lamp. | Inspect/replace the selection switch. | Confirm the fault does not recur for at least one minute; test-vend using the repaired selection switch. |
| 35 | Vending-outlet door switch fault | Check whether the outlet door is being held open; check the display PCB connector. | Inspect/replace the outlet-door switch. | Make a coin vend using a column associated with that switch. |
| 36 | Vending-outlet bottom switch fault | Check whether a product is present at the outlet. | Inspect/replace the outlet-bottom switch. | Make a coin vend using a column associated with that switch. |
| 37 | Vending mechanism fault | Check for a product jam in a sold-out column or in the elevator section. | Remove the jammed product and test-vend. | Test-vend from the affected column; confirm the sold-out indication and fault code clear. |
| 38 | Vending control fault | Check for a product jam in a sold-out column or in the elevator section. | Remove the jammed product and test-vend. | Test-vend from the affected column; confirm the sold-out indication and fault code clear. |
| 39 | Vend-end switch fault | Check whether a product is present at the outlet. | Inspect/replace the vend-end switch. | Make a coin vend from a column associated with that switch. |
| 41 | Vend dispensing motor fault | Check for a jam in a sold-out column or in the dispensing-motor section. | Remove the jammed product and test-vend. | Test-vend from the affected column; confirm the sold-out indication and fault code clear. |
| 42 | Low-temperature food-safety error | Check the cabinet temperature and compressor operation. | Operate the food-safety reset switch; check compressor operation and cooling performance. | Confirm the machine is cooling normally. |

### Memory and communications codes — printed pages 15-2–15-3

| Code | Fault indicated | Checkpoints | Corrective action | Confirm after repair |
|---|---|---|---|---|
| 50 | Clock data error | Check the current time using the keyboard. | Set the current time. | Recheck the time on the keyboard. |
| 51 | Memory data error | — | Re-enter all data. | Check all data using the keyboard. |
| 52 | Mechanism-specification code not set | Check the mechanism-specification code for every column using the keyboard. | Set the mechanism-specification codes again. | Test-vend and confirm normal vending. |
| 53 | Machine-model designation error | Check for a disconnected vend-board connector. | Check the connector; inspect/replace the vend board. | Test-vend and confirm selection-switch-to-column assignments. |
| 54 | Selection-button configuration error | Check the pushbutton and cross-wiring configuration using the keyboard. | Set the pushbutton and cross-wiring configuration. | — |
| 60 | Communication-line short circuit | Check the communication harness/connectors and each slave board. | Disconnect slave units one at a time to find the faulty board; inspect/replace it. | Confirm vending by inserting a coin. |
| 61 | Selection-control unit communication error | Check slave-board connectors and the communication-line intermediate connector. | Inspect/replace the affected slave board. | Confirm normal display and selection operation. |
| 62 | Dispensing-control unit communication error | Check slave-board connectors and the communication-line intermediate connector. | Inspect/replace the affected slave board. | Confirm vending by inserting a coin. |
| 63 | Roulette unit communication error | Check slave-board connectors and the communication-line intermediate connector. | Inspect/replace the affected slave board. | Confirm normal roulette display and vending by coin. |
| 64 | Printer unit communication error | Check slave-board connectors and the communication-line intermediate connector. | Inspect/replace the affected slave board. | Confirm normal printing. |
| 65 | Data input/output control unit communication error | Check slave-board connectors and the communication-line intermediate connector. | Inspect/replace the affected slave board. | Confirm normal coin vending and normal melody/win-probability operation. |
| 66 | Panel-display unit communication error | Check slave-board connectors and the communication-line intermediate connector. | Inspect/replace the affected slave board. | Confirm normal printing and message display. |
| 67 | Setting/confirmation control unit communication error | Check slave-board connectors and the communication-line intermediate connector. | Inspect/replace the affected slave board. | Confirm keyboard operation and normal display. |
| 68 | Voice-synthesis unit communication error | Check slave-board connectors and the communication-line intermediate connector. | Inspect/replace the affected slave board. | Confirm normal voice output. |
| 69–70 | Subunit 1 / subunit 2 communication error | Check slave-board connectors and the communication-line intermediate connector. | Inspect/replace the affected slave board. | Confirm vending by inserting a coin. |
| 71 | Bill validator communication error | Check the bill validator communication. | Inspect/repair the bill validator communication connection. | Insert and return a bill; confirm vending. |
| 73 | Card reader/writer communication error | Check card reader/writer communication. | Inspect/repair the card reader/writer connection. | Insert, return, and use a card for a vend. |
| 74 | ID-card terminal fault | Check the ID-card terminal. | Inspect/repair the terminal connection. | Insert and return an ID card. |
| 75 | NICS card-terminal fault | Check the NICS card terminal. | Inspect/repair the terminal connection. | Insert and return a card. |
| 76 | Barcode unit communication error | Check barcode-unit operation. | Inspect/repair the barcode unit or its connection. | Confirm normal barcode operation. |

### Bill validator, card, and printer codes — printed pages 15-2–15-3

| Code | Fault indicated | Checkpoints | Corrective action | Confirm after repair |
|---|---|---|---|---|
| 80 | Bill jam | Check for a jammed bill. | Remove the jammed bill. | Insert and return a bill. |
| 81 | Bill payout fault | — | — | — |
| 82 | Bill cashbox full | Check the cashbox. | Collect the bills from the cashbox. | Confirm bill collection. |
| 83 | Stacker fault | Check whether the rear cover is open or closed correctly. | Close the rear cover. | — |
| 84 | Bill-recognition unit fault | Check for a jammed bill. | Remove the jammed bill. | — |
| 85 | Safety-switch fault | Check whether the recognition unit is open or closed correctly. | Close the rear cover of the recognition unit. | — |
| 86 | Bill-validator cashbox left open | Check whether the rear cover is open or closed correctly. | Close the rear cover. | — |
| 1000 | Card unit fault | Confirm vending operation by card. | Inspect/replace the reader/writer (R/W). | Confirm vending operation by card. |
| 1001 | Card jam | Check for a jammed card. | Remove the jammed card. | Insert and return a card. |
| 1002 | Reader/writer head fault | Check the card reader/writer head. | Inspect/replace the card reader/writer. | Confirm vending operation by card. |
| 1003 | Lock commanded by the B.B. section center | Check the card-control unit. | Inspect/replace the card-control unit. | Confirm vending operation by card. |
| 1004 | Card-return switch fault | Check whether the return switch is stuck pressed. | Inspect/replace the return switch. | Insert and return a card. |
| 1005 | All vending stopped by the card slave | Check the card-control unit. | Inspect/replace the card-control unit. | Confirm vending operation by card. |
| 1030 | Printer unit fault | Check printing operation. | Inspect/replace the printer. | Confirm printing operation. |
| 1031 | Paper jam | Check for a paper jam. | Remove the paper. | — |
| 1032 | Printer out of paper | Check whether printer paper is loaded. | Replenish printer paper. | — |
| 1033 | Printer temperature fault | Check printer temperature. | Inspect/replace the printer and temperature sensor. | — |
| 1040 | Receiving a VCCS-related request to stop sales | — | — | — |

## Manufacturer-Specific Codes

### Settings, cooling/heating, payment, and product-lift codes — printed pages 15-4–15-5

| Code | Fault indicated | Checkpoints | Corrective action | Confirm after repair |
|---|---|---|---|---|
| 55 (W) | Price set to ¥0 | Check the selling-price setting. | Set a price other than ¥0. | Confirm the sold-out lamp turns off. |
| 77 | Cooling/heating control unit communication error | Check the connection between the main control box and the main-unit slave box. | Check the controller connections or replace the cooling/heating control unit. | Confirm the fault code has cleared. |
| 79 | Amount-display communication error | Check the connection between the main control box and amount display, including the ISS signal line (5-pin coupler). | Check the connections or replace the amount display. | Confirm the fault code has cleared. |
| 87 | Bill pull-out detected | Check the bill-validator payout sensor. | Cycle power OFF and ON. | Confirm the fault code has cleared. |
| 90 | Cooling-system fault | Check thermistor readings and compressor/fan-motor operation. | Check compressor and fan operation; replace the thermistor if needed. | Confirm the cabinet is cooling. |
| 91 | Heating-system fault | Check thermistor readings and heater/fan-motor operation. | Check heater and fan operation; replace the thermistor if needed. | Confirm the cabinet is warming. |
| 150 | IC selection button not configured | Check the selection-button configuration. | Configure the IC selection button. | Confirm the fault code has cleared. |
| 151 | IC selection button communication error | Check the connection between the main control box and selection button. | Inspect/replace the IC selection button; configure it again. | Confirm normal vending by test. |
| 230 | Product lift: no product dispensed (independent column) | Check product-lift operation and for a jammed product. | Remove the jammed product, cycle power OFF and ON, then open and close the door. | Test-vend and confirm the product is dispensed normally. |
| 231 | Product lift: no product dispensed (all columns stopped) | Check product-lift operation. | Inspect/replace the product lift. | Test-vend and confirm the product is dispensed normally. |
| 232 | Product lift locked | Check product-lift operation. | Remove the cause of the motor lock, cycle power OFF and ON, then open and close the door. | Test-vend and confirm the product is dispensed normally. |

### HOT/COLD control and temperature-sensor codes — printed pages 15-5

| Code | Fault indicated | Checkpoints | Corrective action | Confirm after repair |
|---|---|---|---|---|
| 501 (W) | HOT/COLD setting error | Check the HOT/COLD setting. | Set the cooling/heating changeover switches in the correct combination. | Confirm the fault code has cleared. |
| 506 | Condenser-fan fault | Check condenser-fan operation. | Remove any lock/obstruction from the outdoor fan motor. | After power-on, confirm the condenser fan runs. |
| 555 | Cabinet 1 evaporator sensor 1 fault (sensor 5) | Check the left cabinet's evaporator sensor and temperature. | Check the evaporator temperature; replace its thermistor if needed. | After power-on, wait one minute and confirm no error is displayed. |
| 559 | Cabinet 1 temperature sensor fault (sensor 1) | Check the left cabinet's temperature sensor and temperature. | Check the cabinet temperature; replace its thermistor if needed. | After power-on, wait one minute and confirm no error is displayed. |
| 560 | Cabinet 2 evaporator sensor 1 fault (sensor 6) | Check the evaporator sensor in the second cabinet from the left. | Check its evaporator temperature; replace its thermistor if needed. | After power-on, wait one minute and confirm no error is displayed. |
| 564 | Cabinet 2 temperature sensor fault (sensor 2) | Check the temperature sensor in the second cabinet from the left. | Check the cabinet temperature; replace its thermistor if needed. | After power-on, wait one minute and confirm no error is displayed. |
| 565 | Cabinet 3 evaporator sensor 1 fault (sensor 7) | Check the evaporator sensor in the third cabinet from the left. | Check its evaporator temperature; replace its thermistor if needed. | After power-on, wait one minute and confirm no error is displayed. |
| 569 | Cabinet 3 temperature sensor fault (sensor 3) | Check the temperature sensor in the third cabinet from the left. | Check the cabinet temperature; replace its thermistor if needed. | After power-on, wait one minute and confirm no error is displayed. |
| 570 | Cabinet 4 evaporator sensor 1 fault (sensor 8) | Check the evaporator sensor in the fourth cabinet from the left. | Check its evaporator temperature; replace its thermistor if needed. | After power-on, wait one minute and confirm no error is displayed. |
| 574 | Cabinet 4 temperature sensor fault (sensor 4) | Check the temperature sensor in the fourth cabinet from the left. | Check the cabinet temperature; replace its thermistor if needed. | After power-on, wait one minute and confirm no error is displayed. |

### Card, dispensing-mechanism, and remote-setting codes — printed pages 15-5–15-6

| Code | Fault indicated | Checkpoints | Corrective action | Confirm after repair |
|---|---|---|---|---|
| 1006 | Card pulled out abnormally | Check the card reader's payout sensor. | Cycle power OFF and ON. | Confirm the fault code has cleared. |
| 1401 | Selected-column position switch fails to return | Check the position switch on the sold-out column and whether the position-lever spring has come off. | Inspect/replace the position switch. | Test-vend from the affected column; confirm sold-out and fault indications clear. |
| 1402 | Selected-column position switch fault | Check the position switch on the sold-out column and harness/connector seating. | Inspect/replace the position switch. | Test-vend from the affected column; confirm sold-out and fault indications clear. |
| 1403 | Selected-column carrier switch fault | Check the detection lever and carrier-switch state. | Inspect/replace the carrier switch. | Test all robot-mechanism columns; confirm sold-out and fault indications clear. |
| 1404 | Bottom-row position switch fault | Check the bottom-row column's position switch and harness/connector seating. | Inspect/replace the position switch. | Test-vend from a robot-mechanism column; confirm sold-out and fault indications clear. |
| 1405 | Bottom-row stop switch fault | Check the bottom-row stop switch and harness/connector seating. | Inspect/replace the stop switch. | Test-vend from a robot-mechanism column; confirm sold-out and fault indications clear. |
| 1406 | Selected-column carrier switch fault | Check the detection lever and carrier-switch state. | Inspect/replace the carrier switch. | Test-vend from the affected column; confirm sold-out and fault indications clear. |
| 1410 | Top-row position switch fault | Check the top-row column's position switch and harness/connector seating. | Inspect/replace the top-row position switch. | Test-vend from a robot-mechanism column; confirm sold-out and fault indications clear. |
| 1411 | Top-row position switch fails to return | Check the top-row column's position switch. | Inspect/replace the top-row position switch. | Test-vend from a robot-mechanism column; confirm sold-out and fault indications clear. |
| 2362 | Structure-mode error | Check the configured structure-mode number. | Set the correct structure mode using the remote control. | Confirm the fault code has cleared. |
| 2449 | Lift-up start switch does not turn ON | Check the product-transport lift's up-start switch. | Inspect the up-start switch. | Test-vend and confirm normal product delivery. |
| 2450 | Inner-door flap switch fault | Check the product-transport lift's inner-door flap switch. | Inspect the flap switch. | Test-vend and confirm normal product delivery. |
| 2451 | Outlet-position switch does not turn ON | Check the product-transport lift's outlet-position switch. | Inspect the outlet-position switch. | Test-vend and confirm normal product delivery. |
| 2452 | Dispense-detection switch does not turn ON | Check the product-transport lift's dispense-detection switch. | Inspect the dispense-detection switch. | Test-vend and confirm normal product delivery. |

**Note:** The manual marks codes **55** and **501** with “W”; its note states that W denotes a warning fault. This is a translation of the 2007 manual's guidance; confirm the code against the exact machine configuration before servicing.
