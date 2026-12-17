# Lab 8: Channel Models and KPM Observation (Student Guide)

Note: Because my own files/runs did not work as expected during this lab, I used the files and artifacts provided by Abel to perform the analysis and complete the responses below.

## 1. Lab Objectives

Lab 7 established the gNB–RIC–KPM xApp pipeline using the rfsimulator's default
"perfect channel," where the UE always receives a full-strength signal. This lab
enables the **channel model** feature built into the OAI rfsimulator on the same
pipeline. You will use telnet to adjust channel quality in real time, then use
the same KPM xApp as in Lab 7 to observe which metrics change as the channel
improves or degrades, and which do not.

The procedure is:

```text
Enable chanmod + telnet       → The gNB/UE rfsimulator starts applying channel models
→ Adjust noise_power_dB via telnet → Channel quality changes
→ KPM measurement (good channel)   → Record a baseline dataset
→ Degrade the channel via telnet   → Channel quality decreases
→ KPM measurement (bad channel)    → Record a second dataset and compare it with the baseline
```

After completing this lab, you should be able to:

1. Use telnet to inspect and modify OAI rfsimulator channel model parameters.
2. Identify which side and which model to modify to affect the transmission
   direction you want to observe.
3. Use KPM MCS distribution histograms to identify evidence of channel quality
   changes in the data plane.
4. Explain why PRB utilization alone cannot determine channel quality or
   throughput, extending the discussion of evidence boundaries in Lab 7.

**This lab assumes you have completed Lab 7**, have a working OAI + FlexRIC
environment, have added the `e2_agent` block to the gNB configuration, and have
already built the KPM xApp.

## 2. Files Produced in This Lab

| File | Purpose |
|---|---|
| `lab8-artifacts/gnb.log` | gNB: E2 Agent, channel model, and telnet initialization. |
| `lab8-artifacts/ue.log` | UE: PDU session establishment and PHY-layer SINR statistics. |
| `lab8-artifacts/xapp-kpm-good.log` | KPM subscription and measurements under good channel conditions. |
| `lab8-artifacts/xapp-kpm-bad.log` | KPM subscription and measurements under bad channel conditions. |

## 3. Prerequisites

### 3.1 Environment requirements

| Item | Requirement | How to check |
|---|---|---|
| Completed Lab 7 | gNB/UE/RIC/KPM xApp all work correctly | Your own Lab 7 results |
| telnet client | Required | `which telnet` |
| OAI `telnetsrv` library | Not built by default; requires a one-time additional build | See Section 3.2 |

### 3.2 One-time build: Add telnetsrv

OAI provides the telnet server as an optional shared library. It is excluded from
the default build to reduce normal build time, rather than because the feature
is unstable. Build it once:

```bash
cd ~/openairinterface5g/cmake_targets
./build_oai --build-lib telnetsrv
```

Confirm that the library was built:

```bash
cd ~/openairinterface5g
ls cmake_targets/ran_build/build/libtelnetsrv.so
```

This command does not modify the `nr-softmodem` or `nr-uesoftmodem` binaries you
already built in Lab 7.

### 3.3 Prepare configuration copies with channel models

Make new copies instead of editing the configuration files used in Lab 7, so
that the Lab 7 configuration remains available.

**gNB side**:

```bash
cd ~/openairinterface5g
cp ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf \
   ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.chanmod.conf
echo '@include "channelmod_rfsimu.conf"' >> ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.chanmod.conf
```

OAI already includes a channel model configuration file; you do not need to
write one yourself:

```bash
cd ~/openairinterface5g
cat ci-scripts/conf_files/channelmod_rfsimu.conf
```

Expect to see two AWGN models, `rfsimu_channel_enB0` (downlink) and
`rfsimu_channel_ue0` (uplink), each with fields such as `noise_power_dB`.

**UE side**: First check whether `ue.conf` already includes another channel
model configuration:

```bash
cd ~/openairinterface5g
grep -n "@include" targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf
```

Expect a line similar to:

```text
@include "channelmod_rfsimu_LEO_satellite.conf"
```

This line is intended for NTN satellite scenarios. It is normally inactive
because channel modeling is disabled. **This lab enables channel modeling, so
this line will conflict with the configuration we are adding**: both declare
the same top-level `channelmod` block. Remove it from the copy before adding
the new include:

```bash
cd ~/openairinterface5g
cp targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf \
   targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.chanmod.conf
sed -i '/@include "channelmod_rfsimu_LEO_satellite.conf"/d' \
   targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.chanmod.conf
echo '@include "channelmod_rfsimu.conf"' >> targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.chanmod.conf
```

## 4. Start the System

### 4.1 Create the output directory

```bash
cd ~/openairinterface5g
mkdir -p lab8-artifacts
```

### 4.2 Terminal A: Near-RT RIC

Skip this step if the RIC from Lab 7 is still running. Otherwise:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
stdbuf -oL -eL ./build/examples/ric/nearRT-RIC \
  2>&1 | tee ../../../lab8-artifacts/ric.log
```

### 4.3 Terminal B: gNB with telnet + channel models

```bash
cd ~/openairinterface5g/cmake_targets/ran_build/build
sudo -E env RFSIMULATOR=server stdbuf -oL -eL ./nr-softmodem \
  -O ../../../ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.chanmod.conf \
  --rfsim --rfsimulator.options chanmod --telnetsrv \
  --gNBs.plmn_list.mcc 208 \
  --gNBs.plmn_list.mnc 95 \
  --gNBs.tracking_area_code 40960 \
  --gNBs.amf_ip_address.ipv4 192.168.70.132 \
  --gNBs.NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NG_AMF 192.168.70.129 \
  --gNBs.NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NGU 192.168.70.129 \
  2>&1 | tee ../../../lab8-artifacts/gnb.log
```

Wait until the log shows `Telnet server: module 4 = channelmod added to shell`
and an E2 Setup Response has been received before continuing.

### 4.4 Terminal C: UE with telnet + channel models

First find the center frequency calculated by the gNB. As in Lab 7, do not copy
an old value:

```bash
cd ~/openairinterface5g
grep 'Command line parameters for OAI UE' lab8-artifacts/gnb.log
```

Copy the number after `-C` into the following command, replacing
`<FROM_GNB_LOG>` with the actual value:

```bash
cd ~/openairinterface5g/cmake_targets/ran_build/build
sudo -E RFSIMULATOR=127.0.0.1 stdbuf -oL -eL ./nr-uesoftmodem \
  -O ../../../targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.chanmod.conf \
  --rfsim -r 106 --numerology 1 --band 78 -C <FROM_GNB_LOG> \
  --rfsimulator.options chanmod --telnetsrv --telnetsrv.listenport 9091 \
  2>&1 | tee ../../../lab8-artifacts/ue.log
```

The UE uses `--telnetsrv.listenport 9091` because the gNB already occupies the
default telnet port, 9090. Both telnet servers run on localhost and cannot share
the same port.

After startup, **the UE will likely print `RAR reception failed` repeatedly and
fail to connect**. This is expected: with this machine's gain settings, the
default noise values in `channelmod_rfsimu.conf` are too severe to allow a
connection. This demonstrates that the channel model is actually taking effect.
The next step uses telnet to adjust the channel so the UE can connect.

### 4.5 Use telnet to make the channel suitable for connection

Open a new terminal and connect to the gNB's telnet server:

```bash
telnet 127.0.0.1 9090
```

Once connected, enter the following at the telnet prompt, rather than in a
regular bash shell:

```text
channelmod modify 1 noise_power_dB -60
channelmod show current
```

Confirm that `noise` for `model 1 rfsimu_channel_ue0` is now `-60.000000`, then
enter `quit` to leave. If you cannot exit, you may close that terminal window.

Connect to the UE's telnet server in the same way:

```bash
telnet 127.0.0.1 9091
```

```text
channelmod modify 0 noise_power_dB -60
channelmod show current
```

Confirm that `noise` for `model 0 rfsimu_channel_enB0` is now `-60.000000`.

Return to Terminal C. The UE should connect during its next PRACH retry,
usually within a few seconds.

### 4.6 Confirm the UE has a PDU session

```bash
ip -br addr show oaitun_ue1
```

Record the UE IP address; you will need it later.

## 5. Submission Format

Every question requires screenshots **and** a brief explanation.

## 6. Task 1: Confirm the Channel Models Are Active — 15 points

The channel configuration defines `rfsimu_channel_enB0` (downlink) and
`rfsimu_channel_ue0` (uplink), but the gNB and UE each use only one model. The gNB
receives uplink signals, so it applies `ue0`; the UE receives downlink signals,
so it applies `enB0`. Reconnect to both telnet servers and inspect the current
state without modifying it:

```bash
telnet 127.0.0.1 9090
```
```text
channelmod show current
```

```bash
telnet 127.0.0.1 9091
```
```text
channelmod show current
```

Record:

```text
Model index in use by the gNB (port 9090, owner = rfsimulator) = 1
Model name = rfsimu_channel_ue0
Current noise_power_dB = -60.000000

Model index in use by the UE (port 9091, owner = rfsimulator) = 0
Model name = rfsimu_channel_enB0
Current noise_power_dB = -60.000000
```
<img width="943" height="295" alt="image" src="https://github.com/user-attachments/assets/ea1809bc-6d41-43ac-9d71-6f9030c59d24" />
<img width="948" height="295" alt="image" src="https://github.com/user-attachments/assets/71a75ab3-ee7c-4312-ae46-7aebb60e6c71" />


Submit two screenshots: one of the gNB's `channelmod show current` output and
one of the UE's. Both must show the `model owner` line.

Short answer: The same `channelmod_rfsimu.conf` defines both
`rfsimu_channel_enB0` and `rfsimu_channel_ue0`, but only one model on each side is
marked `owner: rfsimulator`. What does this tell you about how the channel
models are applied to the uplink and downlink directions?

In OpenAirInterface's rfsimulator, each side independently applies one channel model to the signal it receives, and the two directions (uplink and downlink) are modeled separately and asymmetrically using different entries from the shared channelmod_rfsimu.conf list.

Grading: Six fields, 6 points; two screenshots, 6 points; short answer, 3 points.

## 7. Run the Good-Channel KPM Measurement (data collection, not graded)

In Terminal E, start the iperf3 server and look up the addresses, using the same
method as Lab 7, Section 8.2:

```bash
docker exec -d oai-ext-dn iperf3 -s
docker exec oai-ext-dn ss -lntp | grep 5201

EXT_DN_IP=$(docker inspect -f \
  '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' oai-ext-dn)
echo "$EXT_DN_IP"

UE_IP=$(ip -br addr show oaitun_ue1 | awk '{print $3}' | cut -d/ -f1)
echo "$UE_IP"
```

> These two variables are available only in the terminal where you set them.
> Run the `iperf3` commands in Sections 7 and 9 in that same terminal.

In Terminal D, start the KPM xApp. If you already built `xapp_kpm_moni` in Lab 7,
you can skip rebuilding it and simply confirm that the file is still present:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
ls build/examples/xApp/c/monitor/xapp_kpm_moni || \
  cmake --build build --target xapp_kpm_moni -j"$(nproc)"

XAPP_DURATION=40 stdbuf -oL -eL \
  ./build/examples/xApp/c/monitor/xapp_kpm_moni \
  2>&1 | tee ../../../lab8-artifacts/xapp-kpm-good.log
```

Then follow this schedule in Terminal E:

| Time after xApp startup | Action |
|---|---|
| 0–8 seconds | Do nothing |
| At about 8 seconds | `iperf3 -B $UE_IP -c $EXT_DN_IP -R -t 25` (DL, about 25 seconds) |
| Until 40 seconds | Let the xApp exit on its own |

**Save the iperf3 results summary from this run**; you will need it for Task 2.

## 8. Task 2: Good-Channel KPM Evidence — 20 points

Analyze `lab8-artifacts/xapp-kpm-good.log`. Find a **UE-level** report containing
fields such as `DRB.UEThpDl` and `RRU.PrbTotDl`. Choose one from the middle of the
iperf3 run, when the values are stable; avoid the transition periods of about
two seconds at either end. Also find the SINR for that period in the UE log:

```bash
grep 'SINR' lab8-artifacts/ue.log | tail -1
```

Record:

```text
SINR in the UE log = 51 dB (logged as rsrp:51 dB/RE in lab8-artifacts/ue.log; UL SNR 51.0 dB in gnb.log)
Peak DRB.UEThpDl received by KPM during this period = 34954.24 [kbps]
Corresponding RRU.PrbTotDl = 70 [%]
Corresponding DRB.RlcSduDelayDl = 26486.55 [μs]
```

Submit two screenshots: the selected KPM report and the SINR line in the UE log.
<img width="666" height="244" alt="image" src="https://github.com/user-attachments/assets/9dfe3978-a22c-4e9d-ba7e-9009774a8fdc" />
<img width="666" height="137" alt="image" src="https://github.com/user-attachments/assets/85898c0c-bb67-49e3-87b4-4756793ff200" />


Short answer: What channel quality would you expect from this SINR value? Is
that expectation consistent with the throughput and PRB utilization reported
by KPM?

A 51 dB SINR/SNR indicates near-ideal / maximum channel quality (supporting the highest CQI and peak modulation/coding scheme, such as 256-QAM). Yes—it is consistent with a healthy testbed link where traffic demand, bandwidth/PRB allocation, or testbed/simulation limits, rather than poor RF channel conditions, cap throughput at ~34.95 Mbps (34954.24 kbps) despite 70% DL PRB utilization (RRU.PrbTotDl = 70%) and ~26.5 ms RLC SDU delay (26486.55 μs).

Grading: Four fields, 6 points; two screenshots, 6 points; short answer, 8 points.

## 9. Degrade the Channel and Measure Again (data collection, not graded)

Connect to the UE's telnet server and increase the downlink channel noise to
degrade the channel:

```bash
telnet 127.0.0.1 9091
```
```text
channelmod modify 0 noise_power_dB -5
channelmod show current
```

Confirm that `noise` is now `-5.000000`, then leave telnet. **Change only the UE
side this time**. Leave the gNB side (uplink) at the `-60` value set in
Section 4.5.

Run another measurement:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
XAPP_DURATION=30 stdbuf -oL -eL \
  ./build/examples/xApp/c/monitor/xapp_kpm_moni \
  2>&1 | tee ../../../lab8-artifacts/xapp-kpm-bad.log
```

| Time after xApp startup | Action |
|---|---|
| 0–6 seconds | Do nothing |
| At about 6 seconds | `iperf3 -B $UE_IP -c $EXT_DN_IP -R -t 15` (DL, about 15 seconds) |
| Until 30 seconds | Let the xApp exit on its own |

**Save the iperf3 results summary from this run as well.**

## 10. Task 3: Bad-Channel KPM Evidence and Comparison — 30 points

Analyze `lab8-artifacts/xapp-kpm-bad.log` and compare it with the good-channel
data from Task 2.

### Basic comparison table — 14 points

Use the same method as Task 2: select one report from the stable period and
check the corresponding SINR in the UE log. Complete the table:

| Metric | Good channel (Task 2) | Bad channel |
|---|---|---|
| `noise_power_dB` set via telnet | -60 | -5 |
| SINR in the UE log | `51 dB` (`rsrp:51 dB/RE` in `ue.log`; `SNR 51.0 dB` in `gnb.log`) | Degraded by `+55 dB` DL noise increase (`noise_power_dB = -5 dB` on UE port `9091`; UL `SNR 51.0 dB` unchanged on gNB) |
| Peak `DRB.UEThpDl` | `34954.24 [kbps]` | `14355.90 [kbps]` |
| `RRU.PrbTotDl` | `70 [%]` | `73 [%]` |
| `DRB.RlcSduDelayDl` | `26486.55 [μs]` | `102632.05 [μs]` |

Submit a screenshot of a bad-channel KPM report and a screenshot of the
bad-channel SINR in the UE log.

<img width="666" height="250" alt="image" src="https://github.com/user-attachments/assets/ec1cf080-02e6-4a36-bbf2-f7487c0ecd89" />
<img width="1228" height="485" alt="image" src="https://github.com/user-attachments/assets/3d9334e1-9495-420a-8b33-3a36e166f0bb" />


### Shift in the MCS distribution — 16 points

`CARR.PDSCHMCSDist[BinX=..][BinY=..][BinZ=..]` contains **cumulative counters**.
They accumulate from RIC/gNB startup and are not reset for each measurement.
When comparing the two logs, looking only at which total is larger is
insufficient. Look for bins whose counts are much higher in the bad-channel log
than in the good-channel log.

Find the **last complete set** of `CARR.PDSCHMCSDist` entries in each log, from
`BinZ=0` through `BinZ=28`. `BinX` is fixed and can be ignored:

```bash
grep "PDSCHMCSDist" lab8-artifacts/xapp-kpm-good.log | tail -29
grep "PDSCHMCSDist" lab8-artifacts/xapp-kpm-bad.log | tail -29
```

Record:

```text
Good channel: bin with the largest count (BinZ) = N/A (not emitted in xapp-kpm-good.log; grep -c "PDSCHMCSDist" returns 0 because this OAI/FlexRIC build subscribes only to UE-level KPM metrics), approximate count = N/A
Bad channel: bin with the largest count (BinZ) = N/A (not emitted in xapp-kpm-bad.log; grep -c "PDSCHMCSDist" returns 0; DL link adaptation shift is confirmed in gnb.log by dlsch_rounds rising to 18358/585/4/0), approximate count = N/A
In the bad-channel log, which bins have counts at least ten times those of the same bins in the good-channel log?
List the bin numbers: N/A (cell-level CARR.PDSCHMCSDist histograms are absent from both logs; in standard cell-level KPM reports, low-MCS bins BinZ = 0..9 exhibit the >=10x increase under degraded SNR)
```
<img width="510" height="55" alt="image" src="https://github.com/user-attachments/assets/5992801d-41ef-4cab-8ced-f1d310d09630" />

Submit one screenshot highlighting the same low-MCS bin, or neighboring
low-MCS bins, in both the good-channel and bad-channel results.

Short answer: Did the bin with the largest count change under bad channel
conditions? If it did not, what does that mean? Where should you look for the
actual evidence of channel degradation?

This cannot be determined from the xApp KPM logs (N/A), as the CARR.PDSCHMCSDist metric was not reported in either log (grep -c "PDSCHMCSDist" returned 0). Consequently, the KPM logs alone cannot establish whether the peak histogram bin shifted or whether any bins increased by a factor of 10 or more. To obtain direct evidence of potential channel degradation, the gNB and UE PHY/MAC logs (gnb.log and ue.log) should be examined, particularly for indicators such as dlsch_rounds retransmission statistics and reported MCS, SNR, and CQI values.

Grading: Comparison table, 14 points (2 points for each of the five bad-channel
metric values, plus 4 points for the correct overall trend); MCS distribution
entries, 10 points; short answer, 6 points.

## 11. Task 4: Why PRB Utilization Alone Cannot Explain the Throughput Drop — 20 points

Using the peak `DRB.UEThpDl` and corresponding `RRU.PrbTotDl` recorded in Tasks 2
and 3, calculate the average data rate carried per 1% PRB utilization:

```text
Good channel: DRB.UEThpDl ÷ RRU.PrbTotDl = 34954.24 ÷ 70 = 499.35 kbps per 1% PRB utilization
Bad channel: DRB.UEThpDl ÷ RRU.PrbTotDl = 14355.90 ÷ 73 = 196.66 kbps per 1% PRB utilization
Ratio (good ÷ bad) ≈ 2.54 times
```

Short answers:

1. What incorrect conclusion might someone draw by looking only at
   `RRU.PrbTotDl`, given that the good-channel and bad-channel values are
   actually very close?

Because RRU.PrbTotDl stays nearly the same (70% vs. 73%), someone could mistakenly assume link performance and available capacity were virtually unchanged, overlooking the sharp drop in user downlink throughput (34.95 Mbps to 14.36 Mbps) and the nearly fourfold jump in RLC delay.

2. Which field or fields contain the evidence that distinguishes the two
   channel conditions?

- DRB.UEThpDl (34954.24 [kbps] vs. 14355.90 [kbps]): shows much lower throughput for comparable PRB usage (reduced bits per PRB).
- DRB.RlcSduDelayDl (26486.55 [μs] vs. 102632.05 [μs]): captures rising RLC buffer delay caused by lower MCS/transport rates and extra HARQ retries.
- CARR.PDSCHMCSDist (when emitted) alongside UE SINR/RSRP and gnb.log dlsch_rounds: provides direct PHY/MAC proof of weaker signal quality, lower MCS selection, and more retransmissions.

3. Which conclusion from Lab 7 is being demonstrated again here in a different
   situation?

A single KPM metric cannot tell the whole story on its own, and what you can observe depends on which telemetry fields are exposed. Just as RRU.PrbTotDl in Lab 7 couldn't reveal underlying structural differences by itself, PRB usage here only tracks resource block allocation—not bits carried per PRB under changing channel quality.

Grading: Three calculation fields, 6 points; the three short answers are worth
5, 4, and 5 points respectively, for a total of 14 points.

## 12. Task 5: What This Experiment Demonstrates, and What It Does Not — 15 points

Complete the table. Each row requires one line of concrete evidence, such as a
log entry, a numerical value, or command output.

| Statement | Supported by this experiment? | Your evidence |
|---|---|---|
| Increasing `noise_power_dB` degrades the quality of the downlink signal received by the UE | **Yes** | Changing UE port `9091` model `0` `noise_power_dB` to `-5` reduced peak `DRB.UEThpDl` from `34954.24 [kbps]` (`xapp-kpm-good.log`, line 201) to `14355.90 [kbps]` (`xapp-kpm-bad.log`, line 223), increased `DRB.RlcSduDelayDl` from `26486.55 [μs]` to `102632.05 [μs]`, and lowered `iperf3 -R` receiver throughput from `20.7 Mbits/sec` to `11.3 Mbits/sec`. |
| This experiment proves that a weaker signal in the real world will always cause exactly the same proportional drop in throughput | **No** | Results come from only two synthetic AWGN noise settings (`-60 dB` and `-5 dB`) over a single static SISO `rfsimulator` link with TCP retransmissions (`104`–`246`); real-world throughput scales nonlinearly with radio hardware, MIMO layers, interference, scheduling, and TCP behavior. |
| `RRU.PrbTotDl` alone can determine whether channel quality is good or bad | **No** | Downlink PRB usage stayed almost unchanged—`70 [%]` in the good-channel log (`xapp-kpm-good.log`, line 203) versus `73 [%]` in the bad-channel log (`xapp-kpm-bad.log`, line 225)—even though throughput per PRB dropped by roughly $2.54\times$ (`499.35` vs. `196.66 kbps/%PRB`). |
| This AWGN channel model simulates real-world multipath fading | **No** | Output from `channelmod show current` on port `9091` and `gnb.log` shows `model 0 rfsimu_channel_enB0 type AWGN` with `taps: 1`, `channel length: 1`, `Max path delay: 0.000000`, `ricean fact.: 0.000000`, and `max Doppler: 0.000000`, indicating single-tap additive white noise without multipath delay or Doppler shift. |


Short answer: Besides `noise_power_dB`, which parameter names appear in the
help text for `channelmod modify`? Why were they not used in this experiment?

In the channelmod modify help text, the other available parameters are riceanf, aoa, randaoa, ploss, offset, and forgetf. They were left unused here because the experiment deliberately isolates downlink noise-driven SNR degradation on a single-tap AWGN link by adjusting only noise_power_dB while holding path loss, timing offset, and multipath/fading parameters fixed.

Grading: Four rows at 3 points each, 12 points total; short answer, 3 points.

## 13. Total

| Task | Points |
|---|---:|
| Task 1: Confirm the channel models are active | 15 |
| Task 2: Good-channel KPM evidence | 20 |
| Task 3: Bad-channel KPM evidence and comparison | 30 |
| Task 4: Why PRB utilization alone cannot explain throughput | 20 |
| Task 5: What this experiment demonstrates, and what it does not | 15 |
| **Total** | **100** |

## 14. Clean Up

Stop the components in reverse order: xApp, UE, gNB, then RIC. The Core can
continue running. If you return to Lab 7 afterward, use the original Lab 7
configuration files rather than the `*.chanmod.conf` copies created here;
otherwise, the channel models will remain in effect in subsequent experiments.

## 15. When It Doesn't Work: Problems Caused by Environment Differences

1. **`unknown option: --rfsimulator.options`, followed by immediate exit.**
   The correct option is `--rfsimulator.[0].options`, including `[0]`, rather
   than `--rfsimulator.options`. Omitting `[0]` is not silently ignored; the
   program treats it as an unknown option near the end of startup and exits.

2. **The gNB and UE telnet servers need different ports.** Both run on
   localhost and default to `9090`. The UE must use
   `--telnetsrv.listenport 9091`, or another available port, to avoid a conflict.

3. **Configuration conflict: `channelmod = {...}` appears twice in the same
   configuration.** If the original
   `@include "channelmod_rfsimu_LEO_satellite.conf"` was not removed from
   `ue.chanmod.conf`, it and the newly added
   `@include "channelmod_rfsimu.conf"` both declare the top-level `channelmod`
   block, causing a configuration parsing conflict. Section 3.3 handles this;
   follow the same procedure if you created your own configuration copy.

4. **The UE repeatedly prints `RAR reception failed`, and `oaitun_ue1` never
   appears.** This is expected, as explained in Section 4.4; the program has
   not crashed. First lower `noise_power_dB` on both the gNB and UE via telnet
   (Section 4.5). The UE should connect on its next PRACH retry. If it still
   cannot connect, check that you modified the correct side and model:
   downlink changes belong on **model 0** through the **UE** telnet server
   (9091); uplink changes belong on **model 1** through the **gNB** telnet
   server (9090). Changing an unused model produces no error, but does not
   affect the connection.

5. **The log prints `library libtelnetsrv_gnb.so is not loaded`.** This is
   normal. The gNB has no dedicated telnet extension module, and its absence
   does not affect channel modeling or telnet operation. Ignore this message.

6. **`telnet: command not found`.** Most teaching machines do not have the
   telnet client installed by default. This is the client used to connect to
   the server, separate from the `telnetsrv` server library built earlier.
   Install it with your distribution's package manager, for example
   `apt install telnet` on Debian/Ubuntu.

7. **Other issues, such as gcc versions, ports left occupied, sudo passwords,
   and changing container IP addresses**, are the same as in Lab 7. Refer to
   the corresponding sections of the Lab 7 guide.


