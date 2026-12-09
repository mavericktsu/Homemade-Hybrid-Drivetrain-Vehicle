# Getting my DTI HV-500LC talking again

*December 8, 2026*

The cheapest test I did on this inverter was change its name to `TYPE 65`. That little edit ended up telling me more about my USB adapter than watching live data ever did.

I wanted to use DTI CAN Tool without waiting for DTI's adapter to ship, so I tried a **DSD TECH SH-C30A** with a modified CANable firmware. If you came here for the adapter, [here's the exact build I used and how to load it](adapter/README.md). There were two problems along the way, and which one you have makes a big difference.

## Mine went quiet during an update

My HV-500LC announced that it was in the bootloader for a few minutes, then went silent on CAN. I couldn't get a reply after that. I wondered whether my adapter had missed part of the update exchange. I didn't have a recording of those few minutes, so I still don't know what happened there.

I did this work on auxiliary power with the traction supply disconnected. An ST-LINK could still reach the processor over its SWD debug connection. That told me there was something alive on the board. The original flash was read-protected, though, and clearing that protection meant erasing what was in it. I had to make that decision without a backup of my original settings or a copy of any factory trim that might have been stored there. If yours is still answering DTI CAN Tool, I'd start by saving your configuration while you can.

I wrote up [where I connected the ST-LINK, how I identified the pads, and what CubeProgrammer showed](st-link-bench-setup.md) for anyone looking at the same board.

For my hardware revision (3.7), I tested a small replacement startup loader in an emulator with the 5.20 application and my board identity. Its job was just to start the application. Once I'd accepted losing the original flash contents, I programmed my inverter and verified the image. DTI CAN Tool 3.26 then identified it as firmware 5.2, hardware 3.7, and I could read live data again. That was my recovery path for one silent unit. I haven't tested the normal DTI firmware-update process with that loader.

## Mine could read everything but couldn't save a name

This is where I'd start if your symptoms match. The tool was connected on CAN1 at **500 kbit/s**, live readings looked fine, and clicking **Write** gave me **Config save error**. I'd only changed the name. I was half expecting to find a problem with the inverter's flash again.

What gave it away was counting at both ends. I staged the same unchanged settings block three times. It contained **228 bytes**, sent in 57 four-byte pieces. The inverter counted **232, 236, and 236 bytes**. Each excess was exactly one or two whole pieces. From the PC side, all 59 requests in each transfer had been acknowledged, including the start and finish. I could have stared at the USB side all day and missed it.

My adapter sometimes put the same frame on the CAN bus twice. If a transmit-complete interrupt landed at just the wrong point, the adapter could submit a frame again before taking it out of the queue. I fixed that in the adapter and repeated the same three transfers. The inverter counted **228 bytes each time** and accepted all three. Then I went back to the actual CAN Tool, changed the name, and **Write worked**. If you have a working read and a failing write with a homemade adapter, I'd check for duplicate frames before opening the inverter.

## What I still have to check

The **High Voltage Measurement Calibration** field under Advanced is a trim I can save over CAN1. Zero percent is the default 1.000 multiplier. In the emulator, a saved +2% trim survived a restart and raised the computed voltage by 2% for the same sensor input. I'll leave mine at zero until I have a trustworthy DC bus reference to compare it with. The auxiliary-only bench test established communication and a configuration write. Actual voltage accuracy, CAN2 drive control, and running the AXM2 are still ahead of me.

If you're stuck somewhere similar, feel free to [open an issue](https://github.com/mavericktsu/Homemade-Hybrid-Drivetrain-Vehicle/issues). The hardware revision, adapter model, and whether you can **read**, **write**, or get any reply at all are the first things I'd want to know.

[Back to the system map](../README.md)
