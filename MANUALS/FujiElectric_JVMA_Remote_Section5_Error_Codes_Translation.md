# Fuji Electric JVMA Remote Manual — Section 5
## Fault-Code List: English Translation

**Source:** `富士電機製.pdf`  
**Source section:** 5.1, “Fault-Code List”  
**Printed pages:** 5-1–5-4 (PDF pages 49–52)

### Reading and safety notes

- When a fault occurs, the remote control's **Inspection** lamp flashes. Press the **Inspection/Clear** key. The fault code appears on the remote's LCD and on the vending machine's main-door digital display.
- The source prints each fault code using seven-segment-style numerals. The codes below are transcribed as the displayed decimal digits; they are not Japanese text or letter labels.
- Before inspecting or repairing a fault, turn **OFF** the power switch in the **ELB (earth-leakage breaker) box**, as directed by the manual.
- The remedies below translate the manual's guidance; electrical or component repairs should be performed by qualified service personnel.

## Fault codes

| Displayed code | Fault / condition | Corrective action in the manual |
|---|---|---|
| `10` | **Coin mechanism communication error.** The main control box and coin mechanism are not communicating normally. | Check that the coin-mechanism connector is properly connected. If it is connected correctly but communication still fails, replace the coin mechanism. |
| `11` | **¥10 coin signal stuck ON.** The signal remains active after power-up or after a vend has finished. | Check the coin-acceptor section for a jam and remove any jammed coin. If there is no jam but the signal remains active, replace the coin acceptor. Normal operation resumes automatically after the signal turns OFF. |
| `12` | **¥50 coin signal stuck ON.** Same condition as code 11, for the ¥50 coin signal. | Follow the coin-jam and coin-acceptor checks for code 11. |
| `13` | **¥100 coin signal stuck ON.** Same condition as code 11, for the ¥100 coin signal. | Follow the coin-jam and coin-acceptor checks for code 11. |
| `14` | **¥500 coin signal stuck ON.** Same condition as code 11, for the ¥500 coin signal. | Follow the coin-jam and coin-acceptor checks for code 11. |
| `15` | **Return-switch error.** With no coin inserted, the return switch has remained ON for 30 seconds or more. | Inspect the coin mechanism; replace it if abnormal. |
| `16` | **Coin payout failure.** A motor failure, change-tube lift lock, or similar cause has jammed coins in the payout mechanism. | Check for coins jammed in the payout passage and remove them. After confirming the passage is clear, turn the reset switch OFF and then ON to restore power. |
| `17` | **Safety-switch error.** The change cassette is not installed correctly. | Reinstall the change cassette correctly. |
| `18` | **Payout-confirmation switch error.** The coin-payout confirmation switch is faulty. | Check for jammed coins and remove them. |
| `19` | **Coin-acceptor error.** The acceptor is faulty or is not installed correctly. | Check the acceptor's installation and fit it correctly. Replace it if its condition is poor. |
| `20` | **¥10 coin-empty switch error.** There are 20 or more coins in the coin mechanism, but inserting a coin still causes the machine to indicate that no change is available. | Replace the coin mechanism. |
| `21` | **¥50 coin-empty switch error.** Same condition as code 20, for the ¥50 coin. | Replace the coin mechanism. |
| `22` | **¥100 coin-empty switch error.** Same condition as code 20, for the ¥100 coin. | Replace the coin mechanism. |
| `23` | **¥500 coin-empty switch error.** Same condition as code 20, for the ¥500 coin. | Replace the coin mechanism. |
| `24` | **Coin-mechanism cashbox-full signal stuck ON.** A coin jam has caused the cashbox-full signal to be abnormal. | Remove the jammed coin(s), then cycle power OFF and ON. |
| `25` | **¥10 cash/overflow signal stuck ON.** The ¥10 overflow sensor has detected a coin jam. | Remove the jammed coin(s), then cycle power OFF and ON. |
| `26` | **¥50 cash/overflow signal stuck ON.** The ¥50 overflow sensor has detected a coin jam. | Remove the jammed coin(s), then cycle power OFF and ON. |
| `27` | **¥100 cash/overflow signal stuck ON.** The ¥100 overflow sensor has detected a coin jam. | Remove the jammed coin(s), then cycle power OFF and ON. |
| `28` | **¥500 cash/overflow signal stuck ON.** The ¥500 overflow sensor has detected a coin jam. | Remove the jammed coin(s), then cycle power OFF and ON. |
| `30` | **Dispensing motor does not turn** (chain-rack mechanism or similar). The dispensing motor does not start. | Inspect the dispensing slave box or dispensing relay box. Replace the affected box if it is abnormal. Cycle power OFF and ON after replacement. |
| `39` | **Dispensing motor locked** (chain-rack mechanism or similar). The dispensing motor is locked. | Inspect the dispensing slave box or dispensing relay box. Replace the affected box if it is abnormal. Cycle power OFF and ON after replacement. |
| `50` | **Clock data error.** The clock data is incorrect, such as at power-up or while the machine is in standby. | Set the current year, month, day, and time again. |
| `51` | **Memory data error.** Memory data could not be backed up during a power failure. | Check the setting data and re-enter any abnormal data. Check the battery voltage and replace the battery if it is low. |
| `54` | **Selection-button cross-wiring not configured.** One or more selection buttons have no cross-wiring assignment. | Configure the selection-button cross-wiring correctly. |
| `60` | **Communication-line short.** The communication line on the main-control-box side has remained LOW for at least one second. | Replace the main control box. Communication recovery restores operation automatically. |
| `61` | **Door slave-board communication error.** The door slave does not respond or received data is abnormal, preventing normal operation. | Check the VTS signal line (8-pin coupler) and its connection to the door slave. If still abnormal, replace the door slave board. |
| `62` | **Dispensing slave-board communication error.** The dispensing slave does not respond or received data is abnormal, preventing normal operation. | Check the ISS signal line (8-pin coupler) and its connection to the dispensing slave. If still abnormal, replace the dispensing slave. |
| `71` | **Bill-validator communication error.** The bill validator does not respond or received data is abnormal, preventing normal operation. | Check the VTS signal line (8-pin coupler) and the bill-validator connector. If still abnormal, replace the bill validator. |
| `77` | **Cooling/heating slave communication error.** The cooling/heating slave does not respond or received data is abnormal, preventing normal operation. | Check the ISS signal line (8-pin coupler) and its connection to the cooling/heating slave. If still abnormal, replace the cooling/heating slave. |
| `80` | **Bill jam.** A bill has jammed. | Check the bill insertion opening and remove any jammed bill. |
| `81` | **Bill payout error.** A bill is jammed in the payout mechanism or the mechanism is otherwise abnormal. | Check for a jammed bill. If none is jammed, cycle power OFF and ON. |
| `82` | **Bill cashbox full.** The bill-storage cashbox is full. | Collect the bills from the bill cashbox. |
| `83` | **Stacker error.** A jam or similar problem prevents collection by the stacker. | Check the stacker for a jammed bill; cycle power OFF and ON. |
| `84` | **Bill-recognition unit error.** A bill is jammed, or the bill-recognition section is faulty. | Check for and remove a jammed bill. If abnormal, replace the bill validator. |
| `85` | **Bill-validator safety-switch error.** The bill validator has an internal fault. | Inspect the inside of the bill validator and replace it if abnormal. |
| `86` | **Bill-validator cashbox left open.** The bill-storage cashbox lid has been left open. | Close the bill cashbox lid. |
| `150` | **IC selection button not configured.** The ISS selection button has not been configured. | Configure the ISS selection button. |
| `151` | **IC selection button error.** The ISS selection button is faulty. | Inspect the ISS selection button and replace it if abnormal. Reconfigure it after replacement. |
| `230` | **Product not dispensed (product lift).** Product retrieval has occurred and the lift has run three times without delivering a product to the outlet; this has happened twice consecutively. | Remove any jammed product, cycle power OFF and ON, and close the door. Inspect the product lift; replace it if abnormal. |
| `231` | **No product dispensed; all vending stopped (product lift).** Code 230 has occurred three times consecutively. | Remove any jammed product, cycle power OFF and ON, and close the door. Inspect the product lift; replace it if abnormal. |
| `232` | **Product-lift lock.** The lift motor does not run or locks during operation and stops. | Remove the cause of the motor lock, cycle power OFF and ON, and close the door. |

## Additional codes on printed page 5-4 (PDF page 52)

| Displayed code | Fault / condition | Corrective action in the manual |
|---|---|---|
| `250` | **Cooling/heating setting error.** The cabinet's cooling/heating combination mode is set to a prohibited pattern. | Check the cooling/heating combination pattern and set the cooling/heating changeover switches to the correct combination. |
| `251` | **Temperature thermistor 1 fault (left cabinet).** An interior-temperature thermistor is shorted/open, or cabinet temperature is abnormal (80°C or above, or −20°C or below). | Check the left cabinet's temperature; replace its temperature thermistor if abnormal. |
| `252` | **Temperature thermistor 2 fault (second cabinet from the left).** Same sensor fault/temperature conditions as code 251. | Check the second cabinet's temperature; replace its temperature thermistor if abnormal. |
| `253` | **Temperature thermistor 3 fault (third cabinet from the left).** Same sensor fault/temperature conditions as code 251. | Check the third cabinet's temperature; replace its temperature thermistor if abnormal. |
| `254` | **Temperature thermistor 4 fault (fourth cabinet from the left).** Same sensor fault/temperature conditions as code 251. | Check the fourth cabinet's temperature; replace its temperature thermistor if abnormal. |
| `255` | **Temperature thermistor 5 fault (left evaporator).** An evaporator thermistor is shorted, or evaporator temperature is abnormal (80°C or above). | Check the left evaporator's temperature; replace its evaporator thermistor if abnormal. |
| `256` | **Temperature thermistor 6 fault (second evaporator from the left).** Same sensor fault/temperature conditions as code 255. | Check the second evaporator's temperature; replace its evaporator thermistor if abnormal. |
| `257` | **Temperature thermistor 7 fault (third evaporator from the left).** Same sensor fault/temperature conditions as code 255. | Check the third evaporator's temperature; replace its evaporator thermistor if abnormal. |
| `258` | **Temperature thermistor 8 fault (fourth evaporator from the left).** Same sensor fault/temperature conditions as code 255. | Check the fourth evaporator's temperature; replace its evaporator thermistor if abnormal. |
| `2342` | **Outdoor fan motor locked.** The outdoor fan motor is locked. | Remove the cause of the outdoor fan motor lock. |
| `2362` | **Structure-mode error.** The correct structure mode has not been set. | Set the correct structure mode. |
| `2449` | **Lift-up start switch does not turn ON.** The lift-up start switch does not turn ON. | Inspect the lift-up start switch. |
| `2450` | **Inner-door flap switch error.** The inner-door flap switch does not turn ON. | Inspect the inner-door flap switch. |
| `2451` | **Outlet-position switch does not turn ON.** The outlet-position switch does not turn ON. | Inspect the outlet-position switch. |
| `2452` | **Dispense-detection switch does not turn ON.** The dispense-detection switch does not turn ON. | Inspect the dispense-detection switch. |

### Display-code note

The code values in this translation follow the seven-segment numerals shown in the source table. For example, the segmented glyphs in the first table are read as `10`, `11`, `12`, and so on—not as letter-like substitutes. The source pages include codes 10–19, 20–28, 30, 39, 50, 51, 54, 60–62, 71, 77, 80–86, 150–151, 230–232, 250–258, 2342, 2362, and 2449–2452.
