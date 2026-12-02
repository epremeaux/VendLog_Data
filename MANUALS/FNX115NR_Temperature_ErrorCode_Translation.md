# FNX115NR Manual - English Translation
## Hand Held Controller: Temperature and Error Code Reading Functions

**Source Document:** FNX115NR-FNX118NR-FNX121NR Manual (Japanese)  
**Translation Focus:** How to read temperature from the hand-held controller and error codes

---

## 1. How to Read Temperature from the Hand Held Controller

### Location in Manual
- **Manual Reference:** Page 7 (Basic Operation Methods)
- **Function:** Inspection/Clear Key Operations (点検／クリアキー)
- **Mode:** Selection Mode (選択モード)

### Procedure to Read Interior Temperature

#### Step-by-Step Instructions:

1. **Press the Mode/Start-Stop Key** (モード/スタート・ストップキー)
   - The display will show mode number input waiting state

2. **Input Mode Number 7** (モード７を入力)
   - Press the Up/Down keys to navigate to mode 7
   - The mode number will flash on display
   - Press the Mode/Start-Stop key to confirm

3. **Input Operation Item Number 04** (操作項目番号０４を入力)
   - Press the Up/Down keys to input item number 04
   - This corresponds to "Interior Temperature Confirmation" (庫内温度確認)

4. **Press the Mode/Start-Stop Key to Confirm**
   - The selected item will be confirmed

5. **View the Temperature Reading**
   - The interior temperature data will display on both:
     - **Digital Display Meter** (メインドアのデジタル表示器) on the main unit door
     - **Remote Control LCD Display** (リモコン液晶表示部)

### Temperature Data Options (4th Operation Item):

The 4th operation item under Selection Mode allows confirmation of four different temperature readings:

| Selection | Temperature Type | Description |
|-----------|-----------------|-------------|
| **1** | 庫内温 | **Interior Cabinet Temperature** (Primary cooling chamber) |
| **2** | 外気温 | **Outside/Ambient Air Temperature** |
| **3** | エバ温 | **Evaporator Temperature** |
| **4** | 予備 | **Reserve/Spare** (Not used) |

### Direct Temperature Display Feature:

According to the machine specifications:
- **Display Location:** Remote Control
- **Feature:** Interior Temperature Display (庫内温度表示)
- The interior temperature can be directly confirmed via the remote control LCD display during normal operation
- This is noted in the machine's functional specifications as: "庫内温度表示 リモコン表示で確認" (Interior Temperature Display - Confirmed via Remote Control Display)

---

## 2. How to Read Error Codes from the Hand Held Controller

### Location in Manual
- **Manual Reference:** Page 10 (Inspection/Clear Key Operations)
- **Function:** Error Code Confirmation (エラーコード確認)
- **Mode:** Selection Mode via Inspection/Clear Key (点検キー)

### Procedure to Read Current Error Codes

#### Step-by-Step Instructions:

1. **Press the Inspection/Clear Key** (点検／クリアキー)
   - Used to confirm fault contents and clear/copy various data

2. **Navigate to Error Code Function**
   - Press the specialized keys repeatedly until you reach the error code reading function
   - The display will show the item selection menu

3. **Select Operation Item 1** (1回目)
   - **Function Name:** Current Fault/Error Code Confirmation (エラーコード 現在故障の確認)
   - This displays currently active/occurring faults

4. **View the Error Codes**
   - Maximum 16 error codes can be displayed
   - Codes will appear on:
     - **Digital Display Meter** on the machine's main door
     - **Remote Control LCD Display**

### Error Code Confirmation Options:

The Inspection/Clear Key provides multiple fault-related functions accessible sequentially:

| Operation Item | Function | Description | Data Range | Note |
|----------------|----------|-------------|------------|------|
| **1st** | エラーコード 現在故障の確認 | **Current Error/Fault Code Confirmation** | Max 16 items | Continues |
| **2nd** | 過去故障の確認 | Past/Historical Fault Confirmation | Max 16 items | Continues |
| **3rd** | 故障時の投入金額確認 | Inserted Amount at Time of Fault | ¥0～9,990 (10¥ units) | Clear |
| **4th** | 故障時の販売金額確認 | Sale Amount at Time of Fault | ¥0～9,990 (10¥ units) | Clear |
| **5th** | 故障時の残金金額確認 | Remaining Balance at Time of Fault | ¥0～9,990 (10¥ units) | Clear |
| **6th** | 故障時の月日確認 | Date at Time of Fault | 01-01～12-31 | Clear |
| **7th** | 故障時の時分確認 | Time at Time of Fault | 00-00～23-59 | Clear |
| **10th** | 異常発生時の詳細コード確認 | Detailed Code Confirmation at Time of Abnormality | — | Clear |

### Error Code List Reference:

- **Manual Reference:** Page 10-05 (故障コード一覧表)
- A comprehensive **Fault Code List** provides all error codes and their meanings
- When an error code is displayed, refer to this list to understand the fault content and determine appropriate corrective actions

### Important Notes for Error Code Reading:

1. **Service Navigation Feature:**
   - By checking the error code number displayed on the digital display meter, service personnel can quickly understand the fault and provide on-site response
   - This reduces unnecessary service calls (nonsense calls)

2. **Setting Anomaly Indication:**
   - If the display shows "Setting is defective" message
   - Use the remote control's inspection key to confirm the error codes
   - Then contact the service center with the error code information

3. **Automatic Fault Detection:**
   - The machine automatically detects faults in cooling and transport mechanisms
   - Detected fault codes are stored in memory and can be reviewed using the error code confirmation function

---

## Summary Table: Key Functions

### Temperature Reading Access:
- **Key:** Mode/Start-Stop Key
- **Mode:** 7
- **Item:** 04
- **Display:** LCD on remote control or digital meter
- **Information:** Interior temperature (and optional outside/evaporator temperatures)

### Error Code Reading Access:
- **Key:** Inspection/Clear Key (点検／クリアキー)
- **Display:** 1st operation item = Current Error Codes
- **Display Capacity:** Up to 16 current errors
- **Also Available:** Historical errors, fault details, timestamps
- **Reference:** See Fault Code List (Page 10-05) for code meanings

---

## Machine Specifications Relevant to These Functions:

| Specification | Details |
|--------------|---------|
| **Main Control Unit Version** | BA5185 |
| **Remote Control Version** | BA5186 |
| **Remote Control Features** | • Key operation for various settings and confirmation • Digital display for data output • Lighting switch • Fresh Navi switch • Cooling mode switch • Energy-saving mode switch (Lighting, Fan, or Lighting+Fan) |
| **Display Capacity** | • Interior temperature display function • Multiple error code storage and display • Historical fault data retention |
| **Data Storage** | • Up to 16 current error codes • Up to 16 historical error codes • Fault timestamps (date and time) |

---

## Notes:

- This translation covers only the core functionality for reading temperature and error codes from the hand-held controller (remote control/リモコン)
- The manual is 148 pages long and contains extensive information about machine specifications, installation, operation, maintenance, and troubleshooting
- For complete operation procedures and additional features, refer to the full manual
- Document encoding note: Original PDF uses Japanese character set (/90msp-RKSJ-H), which may affect character rendering in some systems
