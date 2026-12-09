# Where I hooked up the ST-LINK on my DTI HV-500LC

*December 9, 2026 · Bench notes from my hardware 3.7 inverter*

When my HV-500LC went quiet on CAN, I wanted to answer one question before touching the firmware. Could I still talk to the processor? The ST-LINK let me do that through four wires. Finding somewhere for those wires to stay put took longer than making the connection.

## Getting oriented

Mine has **HV-500_3.7** on the control board. Looking at the component side with the large perforated metal shield at lower left, the square chip to its right is **U1**, the STM32. The small white connector just above the shield is **J3**. It makes a handy landmark. My probes landed on **JP1**, the little group of three bare pads beside J3. Once the probes were on, they hid the pads and made it look like I'd plugged into the white connector.

On the PC end I used a **STLINK-V3SET**. The blue-and-white unit is the debugger. The extra board in the box, marked **MB1440**, gives it a header for individual wires. I fitted that board and used **CN6**, the six-pin row with `T_VCC`, `CLK`, `GND` and `DIO` printed beside the first four pins. ST's manual has a picture of the two boards and the CN6 pinout in Table 11. [STLINK-V3SET manual](https://www.st.com/resource/en/user_manual/um2448-stlinkv3set-debuggerprogrammer-for-stm8-and-stm32-stmicroelectronics.pdf#page=26)

## Where the four wires went

These are my continuity measurements on one board revision. I used the meter to tell the two end pads of JP1 apart. Rotating the board swaps left and right, and the probes cover the silkscreen just when you want to see it.

| MB1440 CN6 | Connection on my inverter | How I identified it |
| --- | --- | --- |
| 1 · T_VCC | The 3.3 V side of capacitor **C65**, near U1 | That end had continuity to **U1 pin 75**. It gives the debugger a target-voltage reference. |
| 2 · CLK | **JP1 middle pad** | Continuity to **U1 pin 76**, the SWD clock. |
| 3 · GND | **JP1 end pad** with continuity to logic ground | I checked it against MCU ground before attaching the lead. |
| 4 · DIO | **JP1 opposite end pad** | Continuity to **U1 pin 72**, the SWD data line. |

I left **CN6 pins 5 and 6** open for this check. I had traced a reset point on **C73** to **U1 pin 14**, but Hot Plug worked with the four connections above.

## The bench check

I kept traction HV disconnected throughout. Before reaching inside an inverter, the DC link needs to be isolated and verified discharged with appropriately rated equipment. The readings below were taken on the low-voltage control board. [DTI HV-500 user manual, discharge section](https://5347957b-ed98-478b-b07e-d03316772d02.filesusr.com/ugd/7886b7_04771653dc8446619b9c509006274fa0.pdf#page=6)

I placed the probes and checked resistance with **auxiliary power off and the ST-LINK unplugged from USB**. My meter read about **0.5 Ω** with its tips together. With the leads fitted, I saw about **1 Ω** from CN6 pin 1 through to U1 pin 75. That was particularly helpful at C65. The clip took up the whole end of the capacitor, but checking from the header to the chip let me verify the connection without disturbing it. I also checked the neighboring pads for an accidental bridge.

With the clips secure, USB powered the debugger and **13 V auxiliary power** supplied the inverter. STM32CubeProgrammer showed **3.29 V** at the target. In the ST-LINK connection panel I used **SWD**, **Hot Plug**, and **50 kHz**. My first attempt actually said *Unable to get core ID* even with a good voltage reading. The voltage told me the reference lead was making contact. It couldn't tell me whether the clock and data clips were.

After powering down, reseating those probes and checking continuity again, I could read the device ID. CubeProgrammer reported **0x413**, an **STM32F4 Cortex-M4** in the F405/F407/F415/F417 group. That's as specific as I can get from that ID. Getting the same ID on repeat reads was the result I wanted. The processor could answer through SWD while CAN was silent.

That's a useful place to stop and take stock. Identifying the chip didn't require changing its flash. Clearing read protection on mine later erased the original contents, which was a separate decision. If you're chasing a similar failure, feel free to [open an issue](https://github.com/mavericktsu/Homemade-Hybrid-Drivetrain-Vehicle/issues) with the board revision, the target voltage CubeProgrammer shows, and the exact connection message.

[Back to the inverter recovery and CAN adapter story](README.md)
