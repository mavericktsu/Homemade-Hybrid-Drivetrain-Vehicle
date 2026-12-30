# December 29, 2026 — Moving the clutch controller onto a Teensy

**I tested the iBooster on the unloaded bench after installing IB06 and it worked.** The [capture I've included](../data/ib06-inhibited-can.csv) is from the earlier checkout with the booster switched off. I don't have a synchronized travel trace here from the powered run.

## Why I moved the loop

My [original PC helper](../protocol.md) could move the rod, but the car won't have somebody sitting there starting a handshake. I also don't want the EMU Pro 16 spending time managing Bosch rolling counters, checking two feedback buses and adjusting a request every 10 ms just to open a clutch.

I moved that work to a **Teensy 4.0 on an SK Pang Rev D triple-CAN board**. The EMU's normal job is to decide whether it wants the engine connected. The Teensy turns that decision into a position target, handles the native Bosch messages and reports what it sees. On the bench the PC runs the vehicle model and stands in for the EMU, Hardwire PDM28 and auxiliary display. It uses the same project CAN messages I intend those controllers to use in the car, in both directions.

## My starting setup

I used the same [Tesla P1045523-00C](../hardware.md), secured and unloaded, with the master cylinder removed. The only position measurement was the Bosch internal reading. I had no clutch, running engine, pressure sensor or independent travel sensor attached.

| Teensy connection | December bench | Intended installation |
| --- | --- | --- |
| CAN1 | CANable serial adapter to the PC | Shared vehicle network on EMU CAN2 |
| CAN2 | Bosch private/Yaw bus | Dedicated Bosch control and feedback |
| CAN3 | Bosch Vehicle bus | Dedicated Bosch monitoring |
| Power | Micro-USB to the Teensy | Separate 12 V supply to the carrier, planned on PDM output O17 |

All three pairs run standard 11-bit Classic CAN at 500 kbit/s. **Bosch Vehicle on CAN3 and the car's shared network on CAN1 are different buses.** I kept the Bosch pairs separate this time. In November I had [joined them for observation](../hardware.md#later-combined-bus-experiment) and had to distinguish two uses of `0x38D`.

I ran into two separate problems getting here. I found a loose position-sensor connection after a mode 1 fault and an input rod that felt locked. Later, when Yaw was talking but Vehicle was silent, correcting the Vehicle pair got CAN3 talking. I wouldn't use mode 1 alone to diagnose a loose connector.

## What the controller does

I programmed IB06 to start the Bosch handshake with no PC attached. I checked that startup sequence offline. It waits for valid traffic on both Bosch buses, a stable reading near rest and no driver-input indication. After a clean second it sends the disabled request and companion frames on Yaw. It looks for a second of stable mode 7 before reporting linked rest. The disabled messages continue between strokes. **Linked** describes communication. I still need actual feedback to tell whether a request moved anything.

I use **OPEN** for disconnecting the engine. On this bench that extends the booster toward **1508 raw**. **CLOSE** returns it toward **320**. The [earlier tests](2026-10-30-endpoint-characterization.md) put the repeatable remote plateau at 1579. The working target is about 45% of my 320–2961 manual span. I still don't know how much of the clutch's release travel that buys me.

The Teensy runs the position loop at 100 Hz. The binary profile uses gain 12 going out and 4 coming back, a request offset limited to ±5120 and an eight-count neutral band. I can keep requesting OPEN, hold it and ask for CLOSE repeatedly without rebooting. For setup work the auxiliary controller can request a gentler partial stroke. I change that target at rest.

### What goes over CAN1

These IDs belong to my project. The [IB06 CAN database](../data/ib06-vehicle-can.dbc) records the exact fields, units and codes for both directions. The EMU only needs one regular transmit frame and one receive frame for the binary request and status exchange.

| ID | Sender | Rate | What I use it for |
| --- | --- | --- | --- |
| `0x550` | EMU Pro 16 | 50 Hz | OPEN bit, control authority, reset permission and the last status counter received |
| `0x551` | Teensy | 50 Hz | Phase, fault, reset request and count, internal position, mode, freshness and rolling counter |
| `0x552` | PDM28 | 20 Hz | O5 state, protection trip and rolling counter |
| `0x553` | Auxiliary controller | 50 Hz during position control | Raw target, status echo and checksum. Also carries stop and clear requests |
| `0x542` | Teensy | 5 Hz | Port assignments, link, control owner, reset progress, errors and firmware revision |

A valid EMU or PDM frame starts the upstream reports. They expire after 180 ms of upstream silence. That keeps the Teensy from continually transmitting into an empty CAN1. The Bosch handshake runs independently. On the PC, **Connect CANable** just opens the adapter.

The EMU echoes the latest `0x551` counter in its four-byte request. A frozen echo can't keep a command alive. The old PC discovery exchange is gone. IB06 allows 150 ms for a fresh EMU request or auxiliary update and 180 ms for a fresh PDM report. For auxiliary control, the EMU grants authority with OPEN low. The auxiliary target is 320 for rest or 336–1508 for a stroke. The PC can order those messages consistently. I still have to check their timing with separate devices.

## What I checked

| Evidence | Result |
| --- | --- |
| **Recorded on CAN1 with Bosch power off** | I installed IB06 and sent inhibited EMU requests and simulated PDM reports. The adapter received 159 consecutive status frames and 16 revision-6 detail frames. No CAN controller errors were reported. Position remained unavailable and enable stayed clear. |
| **Observed with Bosch power on** | The unloaded bench test worked. I haven't measured IB06 transit times, repeatability or a loaded release point in that run. |
| **Replayed offline** | I fed 631 position samples from an October stroke through the IB06 request path with regenerated counters and a test Vehicle heartbeat. The controller reached Holding and Closed. |
| **Checked offline** | I exercised startup without a host, loss of feedback and requests, stale OPEN after recovery, manual takeover, repeated cycles and the reset sequence. I also caught a disconnect in the same status interval as CLOSE. IB06 now accepts that withdrawal without waiting for another counter. |

One useful detail in the recorded check is that the simulated PDM said O5 was on while the actual booster was off. The Teensy still reported position unavailable (`0xFFFF`). An output report by itself can't tell me the booster has power or that the clutch has moved.

## Launch and stop

The PC models the pedals, road speed, gear and rpm. With the panel connected, **Launch & stop** requests real movement. It asks for OPEN at standstill, waits for the measured holding state, then runs a ten-second first-gear acceleration, coast and braking sequence. It finishes holding OPEN at zero speed. CLOSE requests a controlled return. With the adapter disconnected I can preview the vehicle demand only.

The important rpm is what the engine **would** turn if connected. Otherwise the engine idling happily with the clutch open would immediately tell the controller to close it again. With a 2.60 first gear, provisional 3.55 final drive and nominal 646.2 mm tire diameter, 900 rpm works out to **7.38 mph**. On acceleration I request CLOSE there. Slowing down, I request OPEN below 800 rpm, or **6.56 mph**. Between those speeds I leave the request alone.

For a timing comparison I went back to the October 30 unloaded report, case `release_45_g4_c5120`. In that report “apply” means extending the booster, which is the direction I call clutch release.

| Direction | October 10–90% transit | October settled | Starting comparison target |
| --- | ---: | ---: | ---: |
| OPEN, extend | 240 ms | 731 ms | 250 ms |
| CLOSE, return | 840 ms | 2,040 ms | 800 ms |

I rounded the transit times for the display. They aren't an automotive standard or a delay built into the command. The panel compares the middle 80% of each complete stroke against those times using 20 ms status samples. It excludes the initial OPEN and leaves interrupted strokes unscored. Settling includes a 200 ms dwell. That distinction matters here. The October return covered the middle of the stroke in less than a second but took just over two seconds to settle.

## What happens if the booster faults?

I previously [restored handshake acceptance by cycling the electronics feed](2026-10-30-command-loss-and-recovery.md). I want the PDM to interrupt **O5 for the Bosch electronics** while **O17 keeps the Teensy alive** to watch what happens. The PDM wasn't wired for this test.

For a persistent mode 1 the Teensy can request a reset when motion is inhibited, the EMU grants a stopped and unloaded reset window, both feedback buses are valid, the rod is at rest and the PDM reports healthy power. The PDM would time the interruption locally. The PC models a 600 ms O5 interruption in its report only. The Teensy checks for an off report, silence on the Bosch buses, power restoration and a fresh handshake. Traffic continuing through the reported interruption fails the silence check.

In a six-minute **software test** with no O5-off response, the controller issued **15 requests** and kept the fault visible. Retries back off to 30 seconds and have no fixed attempt limit while the prerequisites hold. A missing input or a protection trip can prevent a reset. A mechanical fault or deliberate stop still needs inspection.

**Recovering the link and resuming movement are separate decisions.** IB06 requires a fresh idle or CLOSE baseline after recovery. An OPEN held high across the fault won't restart motion by itself. I still have to decide how the vehicle supervisor will reconcile an outstanding OPEN request with actual clutch state and torque while recovery is in progress.

## What comes next

1. Record a powered IB06 launch and stop with the request, raw position and transition times together. Compare consecutive cycles and watch for missed endpoints.
2. Verify startup on the carrier supply without USB. Check CAN ID ownership, message timing and timeouts with the actual EMU, auxiliary controller and PDM.
3. Measure the O5 interruption and Bosch restart while O17 remains powered. Confirm the logic feed really falls and the Teensy retains the fault through recovery.
4. Establish loaded release travel and the grab point with independent measurements. The internal reading alone can't establish transmitted torque.

[Evidence and file provenance](../data/README.md#ib06-evidence) · [Experiment index](README.md) · [iBooster overview](../README.md)
