
# Lab 6: NTN Initial Access and RRC Connection Setup (Student Guide)

## 1. Lab Objectives

In this lab, you will use the OAI RFsimulator to create a transparent LEO satellite channel and observe how a UE performs synchronization, reads system information, completes Random Access, and establishes an RRC connection in an NTN environment with long propagation delay and Doppler shift.

This lab ends when `RRCSetupComplete` and `RRC_CONNECTED` are observed. Later procedures such as NAS Registration, PDU Session establishment, and user-plane traffic are outside the scope of this lab.

The main procedure is:

```text
Load the LEO satellite channel model
→ Cell search / initial synchronization
→ MIB / SIB1 / SIB19
→ Msg1 PRACH
→ Msg2 RAR
→ Msg3 RRCSetupRequest
→ Msg4 RRCSetup
→ RRCSetupComplete
→ RRC_CONNECTED
```

## 2. Files Produced in This Lab

You will start the gNB, T-tracer recorder, and NR UE and produce the following files from the same experiment run:

| File | Purpose |
|---|---|
| `Lab6-NTN-ue.log` | Observe initial synchronization, SIB19, satellite delay, Doppler, Random Access, and the RRC state. |
| `Lab6-NTN-gnb.log` | Cross-check the gNB, LEO channel model, and RFsimulator state when necessary. |
| `Lab6-NTN-macnr.pcap` | Use Wireshark to inspect MIB, SIB1, SIB19, RAR, and RRC messages. |

Complete the data collection and confirm that RRC Setup succeeded before analyzing your log and PCAP files.

## 3. Prerequisites

Before starting the lab, confirm that:

1. The OAI gNB and NR UE have been built.
2. All commands below are executed from the `openairinterface5g` root directory.

This lab does not analyze Core procedures. The Core is started only to allow the normal SA UE procedure to run reliably.
## 4. Start the NTN System and Collect Data

### 4.1 Create the output directory

```bash
cd openairinterface5g
mkdir -p lab6-artifacts
```

Use three terminals and start the components in this order:

```text
Terminal A: gNB
Terminal B: T-tracer recorder
Terminal C: NR UE
```

### 4.2 Terminal A: Start the NTN gNB

From the `openairinterface5g` root directory, run:

```bash
sudo -E env RFSIMULATOR=server stdbuf -oL -eL \
  ./cmake_targets/ran_build/build/nr-softmodem \
  -O ci-scripts/conf_files/gnb.sa.band254.u0.25prb.rfsim.ntn-leo.conf \
  --rfsim \
  --gNBs.[0].plmn_list.[0].mcc 208 \
  --gNBs.[0].plmn_list.[0].mnc 95 \
  --gNBs.[0].tracking_area_code 40960 \
  --gNBs.[0].amf_ip_address.[0].ipv4 192.168.70.133 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NG_AMF 192.168.70.129 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NGU 192.168.70.129 \
  --T_stdout 2 \
  2>&1 | tee lab6-artifacts/Lab6-NTN-gnb.log
```
<img width="955" height="499" alt="image" src="https://github.com/user-attachments/assets/824f11ca-456e-4a65-b6ca-4c7cbd0488b9" />

When the following message appears, leave this terminal running and continue to the next step:

```text
T tracer: waiting for connection on 0.0.0.0:2021
```
<img width="482" height="37" alt="image" src="https://github.com/user-attachments/assets/f21c7f03-00cd-4d60-87a1-7c8da112c2f0" />

### 4.3 Terminal B: Start the T-tracer recorder

Open another terminal, enter the `openairinterface5g` root directory, and run:

```bash
./cmake_targets/ran_build/build/common/utils/T/tracer/record \
  -d common/utils/T/T_messages.txt \
  -o lab6-artifacts/Lab6-NTN.raw \
  -on WIRESHARK
```
<img width="958" height="391" alt="image" src="https://github.com/user-attachments/assets/ad48a05a-f345-4aab-8464-2833b8c3fec3" />

After the recorder connects, the gNB will continue starting. Wait until Terminal A displays:

```text
Running as server waiting opposite rfsimulators to connect
```

### 4.4 Terminal C: Start the NTN NR UE

In a third terminal, enter the `openairinterface5g` root directory and run:

```bash
sudo -E stdbuf -oL -eL \
  ./cmake_targets/ran_build/build/nr-uesoftmodem \
  -O targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf \
  --band 254 \
  -C 2488400000 \
  --CO -873500000 \
  -r 25 \
  --numerology 0 \
  --ssb 60 \
  --rfsim \
  --rfsimulator.[0].serveraddr 127.0.0.1 \
  --rfsimulator.[0].prop_delay 20 \
  --rfsimulator.[0].options chanmod \
  --time-sync-I 0.1 \
  --ntn-initial-time-drift -46 \
  --initial-fo 57340 \
  --cont-fo-comp 2 \
  2>&1 | tee lab6-artifacts/Lab6-NTN-ue.log
```

<img width="959" height="506" alt="image" src="https://github.com/user-attachments/assets/8d194a9b-54e2-4a2d-aff9-3f2efb4b15e2" />

Do not omit `prop_delay` or `chanmod`. The UE must load the LEO channel model that matches the gNB so that it can decode the PBCH under the simulated delay and Doppler conditions.

### 4.5 Confirm the RRC Setup result

Run the following command in a fourth terminal, or after stopping the UE:

```bash
grep -nE \
'SAT_LEO|propagation delay|Doppler|Initial sync successful|SIB1 decoded|SIB19|4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
lab6-artifacts/Lab6-NTN-ue.log
```

At minimum, you must find the following evidence:

```text
Initial sync successful
Found SIB19
4-Step RA procedure succeeded
Received NR_RRCSetup
State = NR_RRC_CONNECTED
Generating RRCSetupComplete
```
<img width="959" height="389" alt="image" src="https://github.com/user-attachments/assets/8a20baad-85c0-4e09-895b-8ef71da57402" />


### 4.6 Stop the components

When data collection is complete, press `Ctrl+C` in each terminal in this order:

1. NR UE
2. T-tracer recorder
3. gNB

### 4.7 Convert the T-tracer raw file to PCAP

From the `openairinterface5g` root directory, run:

```bash
./cmake_targets/ran_build/build/common/utils/T/tracer/macpdu2wireshark \
  -d common/utils/T/T_messages.txt \
  -i lab6-artifacts/Lab6-NTN.raw \
  -no-bind \
  -to-file lab6-artifacts/Lab6-NTN-macnr.pcap
```

Check the generated files:

```bash
ls -lh lab6-artifacts/Lab6-NTN*
```

At minimum, the following files should exist:

```text
Lab6-NTN-gnb.log
Lab6-NTN-ue.log
Lab6-NTN.raw
Lab6-NTN-macnr.pcap
```

<img width="958" height="386" alt="image" src="https://github.com/user-attachments/assets/a59483d3-8d47-4099-a1c6-9ebacb5db202" />

## 5. Submission Format

Use the log and PCAP files generated by your own experiment for every step. Each screenshot must show enough context to identify the relevant log line, Wireshark frame, or expanded field. Add a brief explanation below each screenshot. You do not need to draw boxes or arrows on the screenshots.

## 6. Task 1: LEO Channel and Initial Synchronization — 15 points

This task uses the UE log to confirm that the UE loaded the LEO satellite channel model and completed initial synchronization in the presence of delay and Doppler shift. These are internal RFsimulator and UE PHY states and cannot be proven using only the MAC-NR PCAP.

### Step 1: Find the LEO channel and synchronization evidence

From the `openairinterface5g` root directory, run:

```bash
grep -nE \
'SAT_LEO_TRANS|propagation delay|Downlink delay|Initial sync successful' \
lab6-artifacts/Lab6-NTN-ue.log | head -n 10
```

Your screenshot must include:

- `SAT_LEO_TRANS`
- Satellite orbit height
- `propagation delay`
- The first `Downlink delay` and `Doppler shift SAT->UE`
- `Initial sync successful` and the PCI

<img width="958" height="343" alt="image" src="https://github.com/user-attachments/assets/9d209dd3-b58b-4e38-b293-809d22fa06e7" />

Record the values from your log:

```text
Satellite orbit height = 600.000000 km
Configured propagation delay = 20.000000 ms
Observed downlink delay = 18.885125 ms
Observed DL Doppler shift = 57.341459 kHz
PCI = 0
```

Submit the screenshot and briefly answer:

1. What do `propagation delay` and the first `Downlink delay` represent? Why might their values not be exactly the same?

propagation delay (20.000000 ms) is the fixed baseline one-way delay manually configured in the RFsimulator. Downlink delay (18.885125 ms) is the actual one-way delay calculated in real time by the LEO channel model. Their values are not identical because the satellite is moving along its orbit, so the real distance between the satellite and the UE changes continuously.

2. Which line proves that the UE successfully found and synchronized with the cell?

Line 99 ([PHY] Initial sync successful, PCI: 0) proves that the UE found and synchronized with the cell. It shows that the UE successfully compensated for the satellite delay and Doppler shift to lock onto PCI 0.

Scoring: complete log screenshot, 3 points; five correct values, 5 points; two reasonable explanations, 7 points.

## 7. Task 2: NR and NTN System Information — 20 points

### Step 1: Find MIB and SIB1 — 8 points

Open your `Lab6-NTN-macnr.pcap` in Wireshark and enter this display filter:

```wireshark
nr-rrc.mib_element || nr-rrc.systemInformationBlockType1_element
```

Select one MIB packet and one SIB1 packet. Expand the following fields:

```text
MIB:
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-BCH-Message
→ mib

SIB1:
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-DL-SCH-Message
→ systemInformationBlockType1
```
MIB :
<img width="959" height="505" alt="image" src="https://github.com/user-attachments/assets/eaf4718b-1a44-45c4-9bea-2093960366fd" />

SIB1
<img width="958" height="502" alt="image" src="https://github.com/user-attachments/assets/d0ac9cf0-87bf-460b-b970-e1a586717e87" />

Submit one screenshot for MIB and one for SIB1, then record:

```text
MIB frame number = 1
MIB transport channel = BCH 0
SIB1 frame number = 2
SIB1 transport channel = DL-SCH 4
SIB1 trackingAreaCode = 00a000
```

Briefly answer below the screenshots:

1. Why do MIB and SIB1 appear repeatedly in the PCAP instead of only once?

MIB and SIB1 are broadcast periodically by the gNB so that any UE powering on, entering the cell, or missing a transmission can read them at any time without sending a request first.

2. Even in an NTN experiment, why must the UE obtain MIB and SIB1 before continuing the access procedure?

MIB gives the UE the parameters needed to locate and decode SIB1.
SIB1 gives the UE cell access information, scheduling details for other system information (such as SIB19), and Random Access (PRACH) configuration needed to send Msg1.

Scoring: two correctly expanded screenshots, 3 points; five correct fields, 2 points; two reasonable explanations, 3 points.

### Step 2: Find SIB19 — 12 points

First enter the following Wireshark display filter:

```wireshark
nr-rrc
```

Press `Cmd + F` on macOS or `Ctrl + F` on Windows/Linux. Select `Packet details` and `String`, then search for:

```text
sib19
```

Expand the following path:

```text
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-DL-SCH-Message
→ systemInformation
→ sib-TypeAndInfo
→ sib19-v1700
→ ntn-Config-r17
```
<img width="959" height="507" alt="image" src="https://github.com/user-attachments/assets/2403fff1-9be1-4782-92b3-f67ea3757312" />


Your screenshot must show the SIB19 hierarchy and the main fields under `ntn-Config-r17`. Record:

```text
SIB19 frame number = 18
Transport channel = DL-SCH 4
ntn-UlSyncValidityDuration-r17 = s5 (0)
cellSpecificKoffset-r17 = 40
ta-Common-r17 = 4627000
ta-CommonDrift-r17 = -230000
ephemerisInfo-r17 type = positionVelocity-r17 (0)
```
<img width="959" height="505" alt="image" src="https://github.com/user-attachments/assets/18009ba5-ace6-4926-b125-6517510df895" />

Next, confirm from the UE log that the UE received SIB19 and calculated NTN compensation:

```bash
grep -n -m1 'Found SIB19' \
  lab6-artifacts/Lab6-NTN-ue.log

grep -n -m1 'timing_advance_ntn:' \
  lab6-artifacts/Lab6-NTN-ue.log | fold -w 110
```
<img width="659" height="143" alt="image" src="https://github.com/user-attachments/assets/6f2d3b33-b678-4428-9c7d-4999c44d29a3" />

Submit one Wireshark screenshot and one UE log screenshot, then briefly answer:

1. Compared with MIB and SIB1, what additional type of information does SIB19 provide?

MIB and SIB1 cover basic cell discovery, access parameters, and RACH configuration, whereas SIB19 provides NTN-specific satellite link compensation data: satellite ephemeris (position and velocity), common timing advance and drift (ta-Common-r17, ta-CommonDrift-r17), uplink synchronization validity duration (ntn-UlSyncValidityDuration-r17), and cell-specific timing offset (cellSpecificKoffset-r17).

2. Why does an NTN UE need timing/drift and satellite position/velocity information?

Because a LEO satellite moves at orbital speed relative to the UE, propagation delay and Doppler shift change continuously. Timing, drift, and ephemeris data allow the UE to compute and track its uplink timing advance and scheduling offset (k2 + k_offset) so its uplink transmissions arrive aligned at the gNB over the long satellite link.

3. Does Wireshark's `cellSpecificKoffset-r17` correspond to `k_offset` in the UE log? What does this comparison prove?

Yes (40 in Wireshark corresponds to k_offset: 40ms in the UE log). Comparing both proves end-to-end handling: Wireshark shows the gNB broadcast the value in SIB19, and the UE log shows the UE received it and applied it in its NTN timing calculation.

Scoring: SIB19 Wireshark screenshot, 2 points; UE log screenshot, 2 points; seven correct fields, 4 points; three reasonable explanations, 4 points.

## 8. Task 3: Random Access — 20 points

### Step 1: Find Msg1 PRACH — 10 points

First, locate PRACH transmissions in the UE log:

```bash
grep -nE 'PRACH' \
  lab6-artifacts/Lab6-NTN-ue.log
```

The UE may transmit PRACH more than once if the first access attempt is not completed. Record the `frame.slot` and `preambleIndex` of each actual transmission in the log, then identify the final transmission that matches the gNB tracer and RAR:

```text
Number of PRACH transmissions in UE log = 215
Successful-chain PRACH frame.slot = 293.4
Successful-chain preambleIndex = 48
```

In Wireshark, clear the display filter. Press `Cmd + F` or `Ctrl + F`, select `Packet details` and `String`, and search for:

```text
RACH Preamble chosen
```

Record:

```text
PRACH tracer frame number = 10803
RAPID = 48
RACH Attempt Number = 0
```
<img width="959" height="507" alt="image" src="https://github.com/user-attachments/assets/af741686-f6cf-49cb-b44b-fbaf172a69f2" />


Submit one UE log screenshot and one Wireshark screenshot, then briefly answer:

1. Which `preambleIndex` in the UE log matches the `RAPID` in the gNB tracer? What does this comparison indicate?

The preambleIndex (48) in the UE log that matches the RAPID (48) in the gNB tracer (on Frame 10803) is the preamble that was actually detected by the gNB. Comparing them shows that the preamble transmitted by the UE matches the preamble received by the gNB on that attempt.

2. If the UE log contains multiple PRACH transmissions but the gNB tracer shows only one RAPID, can you conclude that the other PRACH transmissions were never sent? Why or why not?

No, we cannot conclude that the other PRACH transmissions were never sent. Because of the long NTN propagation delay and Doppler shift, the UE can send multiple preambles before a response arrives, or other attempts may not be shown in that tracer result.

Scoring: two screenshots, 4 points; six correct fields, 3 points; two reasonable explanations, 3 points.

### Step 2: Find Msg2 RAR — 10 points

In Wireshark, press `Cmd + F` or `Ctrl + F`. Select `Packet details` and `String`, then search for:

```text
MAC-NR RAR
```

nts.If it is not found, search for `RAPID` and select the packet decoded as `MAC-NR RAR`. Expand the RAR and record:

```text
RAR frame number = 10805
RA-RNTI = 61 (0x003d)
RAPID = 48
Timing Advance = 13
Temporary C-RNTI = 23120 (0x5a50)
```
<img width="959" height="506" alt="image" src="https://github.com/user-attachments/assets/4e1e32e7-2ad7-492d-ac54-7bcb0223271f" />

Submit one screenshot with the RAR fields expanded, then briefly answer:

1. Does the RAR `RAPID` match the `preambleIndex` from the successful chain in Step 1? What does this indicate?

Yes, the RAR RAPID (48) matches the preambleIndex (48) from the matching attempt. This shows that the gNB is responding to the exact PRACH preamble transmitted by the UE.

2. What is the purpose of the `Temporary C-RNTI` assigned by the gNB in the RAR? In which later RRC message should the same RNTI appear again?

The Temporary C-RNTI (23120 / 0x5a50) is used to identify the UE during Random Access and RRC setup, including for Msg3 scheduling and contention resolution. The same RNTI (23120) should appear again in RRCSetupRequest (Msg3), RRCSetup (Msg4), and RRCSetupComplete.

Scoring: RAR screenshot, 3 points; five correct fields, 4 points; two reasonable explanations, 3 poi

## 9. Task 4: RRC Connection Setup — 20 points

### Step 1: Find Msg3 RRCSetupRequest — 5 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetupRequest_element
```

Select the result and expand:

```text
MAC-NR UL-SCH
→ Context
→ NR Radio Resource Control (RRC) protocol
→ UL-CCCH-Message
→ rrcSetupRequest
```
<img width="959" height="505" alt="image" src="https://github.com/user-attachments/assets/eb0a8aeb-39fb-4f68-bc1e-749e6a52adb7" />

Submit one screenshot with `RRCSetupRequest` expanded and record:

```text
RRCSetupRequest frame number = 10811
Context RNTI = 23120
ue-Identity type = 1
establishmentCause = 3
```
<img width="959" height="506" alt="image" src="https://github.com/user-attachments/assets/41cec91c-b2e7-4baa-bfc8-4583b361d0c4" />


Briefly answer below the screenshot:

1. Does the `Context RNTI` match the RAR `Temporary C-RNTI` from Task 3, Step 2? What does this comparison indicate?

Yes, Context RNTI (23120) matches the RAR Temporary C-RNTI (23120) from Frame 10805. This shows that Frame 10811 (RRCSetupRequest / Msg3) is part of the same Random Access attempt and uses the Temporary C-RNTI assigned in the RAR.

2. Can the RRC connection be considered complete when only `RRCSetupRequest` has been observed? Why or why not?

No, the RRC connection is not complete with only RRCSetupRequest because it is just the UE's initial request; the gNB still needs to send RRCSetup (with contention resolution and radio configuration) and the UE must send RRCSetupComplete.

Scoring: screenshot, 2 points; four correct fields, 1 point; two reasonable explanations, 2 points.

### Step 2: Find Msg4 RRCSetup — 6 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetup_element
```

Select the result and expand:

```text
MAC-NR DL-SCH
→ Context
→ NR Radio Resource Control (RRC) protocol
→ DL-CCCH-Message
→ rrcSetup
→ radioBearerConfig
```
<img width="959" height="507" alt="image" src="https://github.com/user-attachments/assets/03c66805-be73-4fb1-b68f-5779a236b070" />


Your screenshot must show `Contention Resolution`, `Context RNTI`, `rrc-TransactionIdentifier`, and `srb-ToAddModList`. Record:

```text
RRCSetup frame number = 10812
Context RNTI = 23120 (0x5a50)
rrc-TransactionIdentifier = 1
Contention Resolution present = Yes
SRB identity = 1
```

Briefly answer below the screenshot:

1. Is this message sent from the UE to the gNB or from the gNB to the UE? What role does it play in the four-step Random Access/RRC Setup procedure?

This message is sent from the gNB to the UE (Downlink, on RNTI = 23120) as Msg4 in the four-step procedure. It resolves contention for the UE and sets up the RRC connection so the UE can move toward the connected state.

2. `Contention Resolution` and `RRCSetup` appear in the same downlink message, which also contains SRB1 and `masterCellGroup`. What is the gNB completing or configuring here?

The gNB is completing contention resolution and configuring SRB1 (for RRC signaling) along with the initial masterCellGroup radio/MAC/PHY configuration so the UE can exchange RRC messages with the network.

Scoring: screenshot, 2 points; five correct fields, 1 point; two reasonable explanations, 3 points.

### Step 3: Find RRCSetupComplete — 5 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetupComplete_element
```

Select the result and expand:

```text
MAC-NR UL-SCH
→ Context
→ RLC-NR
→ PDCP-NR
→ NR Radio Resource Control (RRC) protocol
→ UL-DCCH-Message
→ rrcSetupComplete
```

Your screenshot must show `UL-SCH`, `Context RNTI`, the PDCP uplink/SRB1 context, `rrcSetupComplete`, and the transaction ID. Record:

```text
RRCSetupComplete frame number = 2829
Context RNTI = 23120
rrc-TransactionIdentifier = 1
selectedPLMN-Identity = 1
```

Wireshark did not showed the RRCSetupComplete, so I used the UE log evidence : 

- **RRCSetupComplete log line:** `line 2829` (`[NR_RRC] [UE 0][RAPROC] Logical Channel UL-DCCH (SRB1), Generating RRCSetupComplete (bytes32)`)
- **Context RNTI:** `23120` (`0x5a50`, assigned in the matching `RAPID 48` RAR under `RA-RNTI 003d` and used for `RA-Msg3` at `298.9` and `NR_RRCSetup` at `299.7`)
- **rrc-TransactionIdentifier:** `1` (matched to `NR_RRCSetup` received on `DL-CCCH (SRB0)` at line `2825`)
- **selectedPLMN-Identity:** `1` (first entry in SIB1 `plmn-IdentityInfoList`, MCC `208` / MNC `95`)
- **Dedicated NAS payload:** `Initial NAS Message: Registration Request` (generated at line `2828` and encapsulated inside the 32-byte `RRCSetupComplete` PDU on `UL-DCCH (SRB1)`)
<img width="956" height="507" alt="image" src="https://github.com/user-attachments/assets/93662f3b-ed8e-4ef8-ab2f-23a1fd97a994" />


Briefly answer below the screenshot:

1. Do this packet's RNTI and transaction ID match the earlier RAR and RRCSetup? What does this prove?

Yes, the RNTI (23120 / 0x5a50) and rrc-TransactionIdentifier (1) match the earlier RAR (Frame 10805) and RRCSetup (Frame 10812, log line 2825). This proves that RRCSetupComplete (log line 2829) belongs to the same Random Access and RRC Setup transaction over SRB1 (UL-DCCH).

2. Which procedure is completed by `RRCSetupComplete`? Even if it carries a `dedicatedNAS-Message`, can you conclude that 5GC Registration is complete?

RRCSetupComplete completes the RRC Connection Setup procedure. Even though it carries the initial NAS Registration Request message, we cannot conclude that 5GC Registration is complete because that only starts the NAS registration procedure with the core network rather than finishing it.

Scoring: screenshot, 2 points; four correct fields, 1 point; two reasonable explanations, 2 points.

### Step 4: Confirm the RRC state — 4 points

Run:

```bash
grep -nE \
'4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
lab6-artifacts/Lab6-NTN-ue.log
```

Submit one UE log screenshot containing all four lines and record their line numbers:

```text
4-Step RA procedure succeeded = line 2824
Received NR_RRCSetup = line 2825
State = NR_RRC_CONNECTED = line 2827
Generating RRCSetupComplete = line 2829
```

Briefly answer below the screenshot:

1. Why is `4-Step RA procedure succeeded` alone insufficient to prove that RRC Connection Setup is complete?

4-Step RA procedure succeeded only shows that the Random Access / contention resolution step succeeded, not that the RRC connection setup is fully completed with SRB1 configured and RRCSetupComplete generated.

2. What does `State = NR_RRC_CONNECTED` prove? Does it also prove that 5GC Registration and PDU Session establishment are complete?

State = NR_RRC_CONNECTED proves that the RRC connection and SRB1 are established between the UE and gNB. It does not prove that 5GC Registration or PDU Session establishment are complete, since those are higher-layer NAS/core network procedures that happen after RRC setup.

Scoring: screenshot, 1 point; four correct line numbers, 1 point; two reasonable explanations, 2 points.

## 10. Task 5: The Complete NTN Procedure, Compared With Terrestrial NR — 25 points

Tasks 1 to 4 asked you to locate individual pieces of evidence. This task asks you to assemble them into one picture, and then to decide what NTN actually changed.

### Step 1: Draw the NTN initial access MSC — 10 points

Using the evidence collected in Tasks 1 to 4, draw a Message Sequence Chart between `UE` and `gNB`. Use the same two-lifeline format you used in Lab 5. Include the following events in the correct order and with the correct arrow direction:

1. LEO channel, propagation delay, and Doppler shift
2. Cell Search / Initial Synchronization
3. MIB, SIB1, and SIB19
4. Msg1 PRACH
5. Msg2 RAR
6. Msg3 RRCSetupRequest
7. Msg4 RRCSetup / Contention Resolution
8. RRCSetupComplete
9. `NR_RRC_CONNECTED`

Label every message with the evidence you recorded for it: a UE log line number or a Wireshark frame number. You may draw by hand or use Mermaid, draw.io, or another tool.

```mermaid
sequenceDiagram
    participant UE as UE
    participant gNB as gNB

    Note over UE,gNB: 1. LEO channel (600 km), propagation delay (20 ms / 18.885 ms), Doppler shift (57.34 kHz)
    Note over UE: UE log: SAT_LEO_TRANS / delay / Doppler

    Note over UE: 2. Cell Search / Initial Synchronization (PCI 0)
    Note over UE: UE log line 99

    gNB-->>UE: 3. MIB / SIB1 / SIB19
    Note right of UE: MIB: PCAP Frame 1<br/>SIB1: PCAP Frame 2<br/>SIB19: PCAP Frame 18<br/>UE log: Found SIB19

    UE->>gNB: 4. Msg1 PRACH (preambleIndex=48, frame.slot=293.4, attempt=0)
    Note right of UE: PCAP Frame 10803

    gNB-->>UE: 5. Msg2 RAR (RA-RNTI=61 / 0x003d, RAPID=48, TA=13, Temp C-RNTI=23120 / 0x5a50)
    Note left of gNB: PCAP Frame 10805

    UE->>gNB: 6. Msg3 RRCSetupRequest (RNTI=23120, ue-Identity type=1, cause=3)
    Note right of UE: PCAP Frame 10811

    gNB-->>UE: 7. Msg4 RRCSetup / Contention Resolution (RNTI=23120 / 0x5a50, TransID=1, SRB1)
    Note left of gNB: PCAP Frame 10812<br/>UE log line 2825

    UE->>gNB: 8. RRCSetupComplete (SRB1, TransID=1, PLMN=1, NAS Reg Req)
    Note right of UE: UE log line 2829

    Note over UE: 9. State = NR_RRC_CONNECTED
    Note over UE: UE log line 2827

```

Scoring: correct order, 4 points; correct arrow directions and UE/gNB roles, 3 points; evidence labelled on every message, 3 points.

### Step 2: Compare against the terrestrial procedure — 10 points

The chart below is the terrestrial initial access procedure you analyzed in Lab 5, on the band 78 rfsim setup used there. Use it as the reference for this step, together with your own Lab 5 work.

```mermaid
sequenceDiagram
    participant UE
    participant gNB
    Note over UE: Cell Search / Initial Synchronization
    gNB-->>UE: MIB / SIB1 broadcast
    UE->>gNB: Msg1 PRACH
    gNB-->>UE: Msg2 RAR (Temporary C-RNTI, Timing Advance)
    UE->>gNB: Msg3 RRCSetupRequest
    gNB-->>UE: Msg4 RRCSetup + Contention Resolution
    UE->>gNB: RRCSetupComplete
    Note over UE: State = RRC_CONNECTED
```

Place your Lab 6 chart next to this one and complete the table below. For every row, state what each lab shows, mark whether the two are the same or different, and name the evidence in your own Lab 6 data that supports your answer.

| Item | Lab 5 (terrestrial) | Lab 6 (NTN LEO) | Same or different | Your Lab 6 evidence |
|---|---|---|---|---|
| Message sequence and message names | Cell search / initial sync → MIB / SIB1 → Msg1 PRACH → Msg2 RAR → Msg3 RRCSetupRequest → Msg4 RRCSetup → RRCSetupComplete → `RRC_CONNECTED` | LEO channel & sync (PCI 0) → MIB / SIB1 / SIB19 → Msg1 PRACH → Msg2 RAR → Msg3 RRCSetupRequest → Msg4 RRCSetup / Contention Resolution → RRCSetupComplete → `NR_RRC_CONNECTED` | Different | PCAP Frames `1` (MIB), `2` (SIB1), `18` (SIB19), `10803` (Msg1), `10805` (Msg2), `10811` (Msg3), `10812` (Msg4); UE log lines `2827` (`NR_RRC_CONNECTED`) and `2829` (`RRCSetupComplete`) |
| System information the UE must read | MIB and SIB1 only | MIB, SIB1, and SIB19 (`ntn-Config-r17`) | Different | PCAP Frames `1` (MIB), `2` (SIB1), `18` (SIB19); UE log `Found SIB19` and `timing_advance_ntn` |
| Timing relationship between Msg2 and Msg3 |  Standard terrestrial slot timing without cell-specific NTN scheduling offset | Shifted by NTN cell-specific scheduling offset (`cellSpecificKoffset-r17 = 40`) to absorb the LEO satellite round-trip delay | Different | PCAP Frame `18` (`cellSpecificKoffset-r17 = 40`), Frame `10805` (RAR), Frame `10811` (Msg3) |
| Number of Msg1 transmissions | Initial sync at line 63 followed by standard RACH/PRACH attempts | Multiple PRACH transmissions (`215` in UE log) before successful completion | Different | `Lab6-NTN-ue.log` (`215` PRACH transmissions, `frame.slot = 293.4`, `preambleIndex = 48`) and PCAP Frame `10803` |
| Source of the timing advance | Closed-loop Timing Advance sent by the gNB in Msg2 RAR | NTN open-loop timing/drift/ephemeris (`ta-Common-r17`, `ta-CommonDrift-r17`, `positionVelocity-r17`) plus RAR `Timing Advance = 13` | Different | PCAP Frame `18` (`ta-Common-r17 = 4627000`, `ta-CommonDrift-r17 = -230000`, `positionVelocity-r17`) and Frame `10805` (`TA = 13`) |
| Final RRC state | `RRC_CONNECTED` | `NR_RRC_CONNECTED` | Same | `Lab6-NTN-ue.log` line `2827` (`State = NR_RRC_CONNECTED`) |

Scoring: six rows completed and correct, 6 points; evidence named for every row, 4 points.

### Step 3: Separate protocol differences from parameter differences — 5 points

Answer briefly below your table:

1. Which rows of your table are differences in the RRC/MAC procedure itself, and which are only differences in parameters, timing, or the radio channel? Justify each answer in one sentence.

- RRC/MAC procedure differences (Message sequence and message names, System information the UE must read, Source of the timing advance): NTN adds SIB19 broadcast and combines UE open-loop timing/drift/ephemeris compensation with RAR timing advance rather than relying solely on closed-loop RAR timing advance.

- Parameter, timing, or radio channel differences (Timing relationship between Msg2 and Msg3, Number of Msg1 transmissions): The 4-step Random Access and RRC setup messages remain the same, while cellSpecificKoffset-r17 shifts scheduling timing for the satellite round-trip delay and multiple PRACH attempts occur due to NTN propagation delay and Doppler shift.

2. Both labs end at `RRC_CONNECTED`. Does the state mean the same thing in both? State what it proves and what it does not prove in each case.

Yes, RRC_CONNECTED means the same thing in both Lab 5 (terrestrial) and Lab 6 (NTN LEO). In both cases, it proves that initial synchronization, Random Access, and RRC Connection Setup (including SRB1) are complete between the UE and gNB, while it does not prove that 5GC NAS Registration, Authentication, or PDU Session establishment are complete because those higher-layer Core network procedures occur after RRC setup.

Scoring: correct separation with justification, 3 points; correct explanation of `RRC_CONNECTED`, 2 points.

## 11. Total

| Task | Points |
|---|---:|
| Task 1: LEO channel and initial synchronization | 15 |
| Task 2: NR and NTN system information | 20 |
| Task 3: Random Access | 20 |
| Task 4: RRC Connection Setup | 20 |
| Task 5: Complete procedure and comparison with terrestrial NR | 25 |
| **Total** | **100** |
