# The USB adapter I used with DTI CAN Tool

My adapter is a **DSD TECH SH-C30A with the STM32F072**. This is the modified CANable build I used with Windows and DTI CAN Tool **3.26** to read my HV-500LC and save its configuration over CAN1. I'd use DTI's supported setup for an inverter firmware update. My testing with this build covers configuration traffic.

**[Download the SH-C30A adapter firmware](https://github.com/mavericktsu/Homemade-Hybrid-Drivetrain-Vehicle/raw/refs/heads/main/systems/dti-hv500lc/adapter/sh-c30a-f072-9fddea4-txfix1.bin)** (31,088 bytes). This file goes on the **USB adapter only**. The CAN Tool and inverter firmware come from DTI.

### Loading it

1. I check the model on the adapter first. Similar-looking SH-C30 and SH-C31 variants have their own firmware. For programming I can leave the CAN plug disconnected and power just the adapter over USB.
2. With the USB adapter unplugged, set its **BOOT** switch to **ON** and plug it back in. Windows should see an STM32 bootloader. The separate **R120** switch controls bus termination and can stay where it was.
3. In STM32CubeProgrammer, select **USB** and connect to the adapter's DFU device. Load the binary at **`0x08000000`**, program it, and enable verification. This replaces the adapter's existing firmware. I keep a copy of the original if I want to go back.
4. Once verification passes, unplug USB, set **BOOT** back to **OFF**, and reconnect. It should now show up as a serial port. Mine was COM6. Use whichever port Windows assigns yours.
5. With the adapter connected to the inverter's **CAN1** configuration bus, open that port in DTI CAN Tool at **500000 bit/s**. I checked that the firmware and hardware versions made sense before trying the name change.

The build identifies itself as `9fddea4-txfix1`. Its SHA-256 is `0feb305c96cae8b7a4d909f2c551d2308a52751eea3ed8c5394b98180c8ab6b3`. It's based on [CANable firmware](https://github.com/normaldotcom/canable-fw) with local SH-C30A and transport changes. [Adapter hardware documentation](https://github.com/dsdtech-official/can-adapters/tree/main/SH-C30A) · [Firmware notices](NOTICES.txt) · [What failed before the fix](../README.md)
