# Motor position: from custom Hall sensors to an RLS Artos encoder

*Status: RLS Artos is the preferred solution under manufacturer feasibility/pricing review, as of December 8, 2026. No Artos unit has been purchased or commissioned with the inverter.*

The **Beyond Motors AXM2** is the electric half of my P2 hybrid drivetrain, mounted between a small-block Chevy and a G-Force G101A. It's a through-shaft axial-flux motor with a **7,500 RPM mechanical limit**, so a conventional shaft-end position sensor is awkward to package. The **DTI HV-500LC** also has specific position-sensor interface requirements.

I started by looking at annular resolvers, considered gear-driving a conventional resolver, and got far enough into a custom three-Hall system to lay out a PCB and plan magnetic tests. Those designs remain useful fallback work, but after investigating the inverter's supported **RLS RM44SI** encoder interface and talking directly with RLS, **the RLS Artos DHR081 readhead and SAR081 magnetic ring are now the leading approach**.

The goal is to use a commercial, annular, contactless position sensor that reproduces the *relevant electrical behavior* of an encoder DTI already supports, rather than build a new sensing system and hope the inverter understands it.

## Why position sensing is demanding

The AXM2 has **10 pole pairs**, so a mechanical-angle error is multiplied by ten when expressed as electrical angle. A 1° mechanical error is 10° electrical. Commutation position must be accurate and timely, not just high-resolution on paper.

Design constraints include:

- **Through-shaft installation:** the position-sensing assembly must coexist with the coaxial drivetrain and shaft coupling.
- **Limited axial packaging:** avoid an additional shaft-end encoder or gear train.
- **DTI compatibility:** use a native inverter sensor mode where possible, without external position-conversion electronics.
- **Speed, temperature, vibration, runout, and retention:** the ring and mounting design must remain reliable at up to 7,500 RPM.
- **Fault behavior:** a position sensor that reports invalid data without being detected could produce unsafe commutation commands.

## Preferred solution: RLS Artos DHR081 + SAR081

RLS application engineer **Dominik Žbogar** has been working with me on a configuration that mimics the DTI-supported **RM44SI 11-bit** encoder. RLS has confirmed that absolute SSI and incremental resolutions can be specified independently, and we deliberately elected to match the 11-bit RM44SI behavior on *both* interfaces to minimize uncertainty.

### Requested configuration

| Parameter | Requested specification / current finding |
| --- | --- |
| Sensor | **RLS Artos DHR081**, housed readhead |
| Magnetic target | **RLS SAR081** annular ring |
| Outputs | **Dual SSI + differential ABZ incremental** |
| Electrical signaling | **RS-422 differential** |
| Absolute output | **11-bit SSI**, 2,048 positions/revolution, natural binary, MSB first |
| Incremental output | **2,048 CPR** after quadrature decoding = **512 PPR** on A/B |
| Index | **Z** channel included in requested ABZ output |
| Minimum edge separation / rated maximum incremental edge rate | **2.5 µs / 400 kHz**, per RLS's proposed specification |
| Maximum application speed | **7,500 mechanical RPM** |
| DTI sensor mode target | **RLS RM44SI 11B** |
| Procurement status | RLS change department evaluating feasibility, scope, cost, MOQ, and lead time |

**CPR versus PPR matters here.** Dominik clarified that 2,048 CPR means 512 A/B cycles (periods) per revolution with ×4 decoding. At 7,500 RPM:

- A/B fundamental channel frequency = 7,500 / 60 × 512 = **64 kHz**.
- ×4-decoded edge/count rate = 7,500 / 60 × 2,048 = **256 kHz**.
- Nominal spacing between decoded edges = **3.906 µs**, above the requested 2.5 µs minimum.

Those calculations give margin against the proposed 400 kHz edge-rate capability. They do *not* establish actual angular accuracy, latency, mounting tolerance, or fault response.

### Why match the RM44SI instead of mixing resolutions?

The inverter's configuration software explicitly offers RM44SI sensor modes, and the **DTI CAN Tool V3.26** screenshot shows **RLS RM44SI 13B** selected along with an *ABI Encoder Counts* setting offering 10-bit/1,024, 11-bit/2,048, 12-bit/4,096, and 13-bit/8,192 choices. This suggests configurability but does **not** prove the firmware supports arbitrary mismatched SSI and ABI counts in every sensor mode.

Rather than rely on that assumption, the requested Artos configuration uses **11-bit on both channels**, matching the known RM44SI 11B reference. The tool's **500 kbps CAN connection is unrelated to the SSI clock frequency**.

## What we learned about the DTI SSI interface

We investigated the HV-500LC firmware rather than assuming that the RM44SI's published maximum SSI clock of 4 MHz is what the inverter actually generates.

The working conclusions reported to RLS in November 2026 were:

| Item | DTI behavior inferred from firmware | Relevance to Artos |
| --- | --- | --- |
| SSI clock | **~164 kHz** | Below Artos's **500 kHz standard SSI maximum** |
| Clock polarity | **Idle high** | RLS confirms idle-high is Artos default |
| Sampling | First clock edge; initial sampled bit discarded in DTI decoding | RLS's standard timing diagram was reviewed against this behavior |
| Transaction | **16 clock pulses per read** | DTI need not consume the complete Artos frame |
| Position extraction | **11-bit absolute position**, with initial sample discarded | RLS confirms **MSB first** and **no padding bits** for requested position data |
| Between-read timing | ~**2 ms** between identified initialization reads | Much longer than Artos's nominal SSI frame reset timeout |

**Evidence boundary:** these DTI timing and decoding details are findings from firmware analysis and our email to RLS, **not a published DTI timing guarantee**. In particular, the ~2 ms interval was seen between *identified initialization reads*; it should not be represented as a verified runtime polling interval. The ~164 kHz frequency likewise remains a firmware-analysis result rather than an oscilloscope measurement.

### SSI trailing bits and frame alignment

The **RM44SI** provides the absolute position in its SSI format. The standard **Artos** frame appends an **error bit, warning bit, and 16 detailed status bits** after the position field. At first that looked like a showstopper.

RLS clarified that **the SSI master can stop clocking before reading the complete Artos frame**, and the Artos discards unclocked trailing bits after its reset timeout. RLS also confirmed **MSB-first position bits with no padding**. These facts, together with the DTI position extraction observed in firmware, make the normal-position-read case promising without removing Artos's diagnostic fields.

There is one distinction worth preserving: **RLS has confirmed the Artos transmission format, not personally qualified this specific Artos configuration on our DTI HV-500LC**. The correspondence and firmware analysis strongly support compatibility, but final bit alignment and fault handling must still be tested on the actual system.

### Clock-edge question resolved at the design level

I described the inverter as **idle-high, first-edge sampling**. Dominik initially asked what “first-edge” meant and explained that RLS could not alter its default sampling timing. His annotated Artos timing diagram shows clock idle high and data timed around the falling-edge cycles. This matches the working interpretation of the inverter's SSI mode; it does not require a custom SSI clocking implementation from RLS.

### Inverter hardware and software context

Our inverter is a **DTI HV-500LC hardware revision 3.7**, originally observed with firmware **4.51**, and investigated for firmware **5.20** compatibility. DTI CAN Tool **V3.26** communicates with it over CAN and exposes the RM44SI encoder modes. That CAN link is the programming/control network, not the SSI encoder transport.

## What RLS has confirmed, and what is pending

From the November–December 2026 email exchange:

- **Confirmed by RLS:** independent configuration of absolute and incremental resolutions; 2,048 CPR = 512 PPR; Artos's default idle-high clock behavior; master-controlled partial SSI reads; MSB-first position without padding; availability of dual SSI + ABZ as the proposed configuration.
- **Proposed / requested:** DHR081 + SAR081, 11-bit SSI and 2,048 CPR incremental, RS-422 differential outputs, 2.5 µs minimum edge separation / 400 kHz maximum output edge rate, and operation at 7,500 RPM.
- **Pending from RLS change department:** final feasibility of that exact combination, whether any changes are needed, production quotation and NRE, minimum order quantity, delivery timeline, and a definitive configured part number.
- **To verify in commissioning:** correct position decoding and phasing, offset calibration, position latency, Z/index use, sensor diagnostic/fault response, and accuracy under operating speed and temperature. The SAR081 ring's installation tolerances and mechanical retention also need to be checked against final manufacturer guidance.

RLS originally asked for a business case because altering production firmware can incur non-recurring engineering costs. The objective now is to **minimize special firmware work**, not to request customization for its own sake.

## Mechanical integration still to design

The readhead/ring architecture solves the shaft-end packaging problem in principle, but doesn't by itself finalize the installation:

- Place the SAR081 ring concentrically on a properly supported rotating surface with a defined mechanical reference to the motor rotor.
- Design a secure, speed-rated ring retention strategy; do not rely on an unvalidated adhesive or printed carrier.
- Provide a rigid adjustable mount for the housed DHR081 readhead, maintaining the specified sensing gap and alignment over temperature and vibration.
- Check allowable runout, axial displacement, thermal growth, adjacent ferrous materials, and clearance within the AXM2-to-transmission adapter.
- Establish electrical position zero and polarity relative to the motor before any powered commutation test.

The final physical dimensions, air-gap values, and retention provisions will come from the chosen SAR081/DHR081 configuration and installation drawings, rather than assumptions from the previous resolver or Hall designs.

## How we got here: alternatives considered

### 1. Annular 1X resolver — Admotec Rotasyn

I first tried to retain the inverter's resolver workflow. The **Admotec Rotasyn RO10080-M-R060** offered a **60 mm bore** and could theoretically fit around the through-shaft. We discussed **7 Vrms at 10 kHz** excitation and a mounting concept using a roughly **61 mm shoulder**, sleeve, snap-ring/spacer retention, and an adjustable stator.

This avoided the shaft-end obstruction but added rotor retention, concentricity, stator alignment, and significant custom machining. The quoted resolver economics were also difficult to justify for a one-off project. Multispeed resolvers were not a simple substitute for the DTI's **Tamagawa-style 1X** expectation.

### 2. Off-axis resolver with 1:1 gears

A side-mounted standard resolver would clear the drivetrain axis but introduce gears, bearings, high-speed moving parts, and backlash. With **10 pole pairs**, mechanical backlash translates directly into amplified electrical-angle error. It was a poor trade.

### 3. Custom 20-pole, three-Hall encoder

The next concept used **three TI DRV5013AG bipolar Hall latches** and a **20-pole alternating N/S ring**, matching the AXM2's 10 pole pairs. Sensors **120° electrical apart** correspond to **12° mechanical** spacing; magnet poles are **18° mechanical** apart.

I laid out a small EasyEDA board with Hall A/B/C, 5 V, and ground, and considered **6 × 2 mm N42SH** magnets and custom axial multipole rings. The original ring layout used an **80 mm pitch diameter**; larger radii were subsequently considered. A [linear magnetic test fixture](test-plan.md) was planned to measure switching repeatability, hysteresis, spacing, and air-gap sensitivity before making a full rotating assembly.

The approach is still a fallback, but three discrete Hall states give **6° mechanical between ideal combined transitions** (60 transitions per revolution), not the continuous high-resolution position data of an absolute encoder. It also leaves magnetic accuracy, inverter Hall-mode startup/interpolation behavior, rotor retention, and balance to be developed and validated. The PCB and proposed fixture were not tested on the DTI.

### 4. Other encoder and interface ideas

We also explored third-party annular position sensing and potential intermediate electronics to translate incompatible data formats or downsample output. Those add firmware, integration, and safety work. **Artos is attractive specifically because it appears to use the inverter's existing RM44SI mode directly**, without a custom intermediary.

## Next actions

1. Receive RLS's feasibility, pricing, MOQ, lead time, and final configuration/part number.
2. Obtain final DHR081/SAR081 mounting and electrical drawings and design the integrated rotor/readhead brackets.
3. When the motor and inverter can be commissioned together, verify position, direction, absolute/incremental agreement, index behavior, offset and latency.
4. Validate loss-of-signal, invalid-position and encoder-error behavior before enabling meaningful motor torque.

## Current conclusion

**The RLS Artos DHR081 + SAR081 is the preferred motor-position solution.** Matching the **RM44SI 11B** format gives a straightforward integration path, and our firmware analysis plus detailed exchanges with RLS have resolved most normal-operation interface questions. The custom Hall system and annular resolver remain documented as alternatives, not the selected build direction.

This is a **strong candidate pending RLS commercial/engineering approval and physical commissioning**, not a claim that the inverter–encoder combination has already been proven in operation.
