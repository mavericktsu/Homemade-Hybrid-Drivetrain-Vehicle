# Evidence I've included

I've published a small selection of my recorded results so the notebook has more behind it than conclusions. The excerpts come from saved local reports and adapter readings. I've kept the full source captures and working software local.

| File | Contents |
| --- | --- |
| [Gain-response excerpts](gain-response-excerpts.csv) | 523 feedback samples from four 0–40% applies: gains 20, 32, 48, and a gain-48 repeat |
| [Gain-response summary](gain-response-summary.csv) | Transit, settling, overshoot, and original case verdict for those four applies |
| [Endpoint summary](endpoint-summary.csv) | Thirteen probes, their request/limit settings, plateau values, and post-probe response checks |
| [November remote-control summary](remote-control-investigation-summary.json) | Request-pattern endpoint comparison, stepped holds, 82-case discovery coverage and source-file hashes |
| [Run manifest](run-manifest.json) | Source capture/report SHA-256 hashes, recorded helper versions and source-file hashes, calibration, and provenance notes |
| [IB06 CAN1 checkout](ib06-inhibited-can.csv) | Decoded status and detail frames from the real Teensy with booster power off |
| [IB06 vehicle CAN database](ib06-vehicle-can.dbc) | Message definitions for the EMU, Teensy, PDM28 and auxiliary controller |

## IB06 evidence

The [December experiment](../experiments/2026-12-29-teensy-clutch-controller.md) includes two separate hardware checks. The CSV documents the **inhibited network checkout only**. The successful powered test is an observation without a corresponding timed trace here.

I decoded the CANable receive stream into one row per Teensy report. `adapter_read_ms` is elapsed time from the start of the host polling loop, rounded to milliseconds. Multiple messages can share a read. Use the sequence counter to check continuity. These times include USB buffering and aren't hardware timestamps. The eight-byte payload is hexadecimal. Blank columns don't apply to that ID.

- All 159 `0x551` reports are present in sequence from 1 through 159. Raw 65535 marks an unavailable position. Enable, position validity and the O5 pulse request stayed clear throughout.
- All 16 `0x542` frames identify revision 6. The controller never reported available for motion.
- The PC sent inhibited EMU requests and a simulated healthy O5 report. The CSV contains the **Teensy's replies**. It contains no physical O5 voltage, Bosch position samples or independent record of transmitted requests.

The DBC describes the interface implemented on this bench. These are my project IDs. I haven't verified the actual EMU or PDM configurations against it yet.

| Retained source | SHA-256 |
| --- | --- |
| IB06 Teensy 4.0 image | `6cb916e3bc6139346f882082cef658b911a9b92edf04e59848d8f992b36fa603` |
| Inhibited CANable receive log, before CSV conversion | `8e42fa6743c91cc42350f2eb452e90f6d4f61531141ddb5f08b179f76537e014` |
| October timing report `test_suite_20261030_124831_794520.md` | `8f5243e70b39697e761e0d55752ee1206bca13749750e03bdb612d7b2d608c1b` |

The earlier run manifest covers the original experiments. These three hashes identify the local files used for the December note. I've kept the firmware, panel, raw receive log and original timing report local.

## How to read the gain excerpts

Each row identifies a trace, source session, historical case number, gain, elapsed seconds, raw position, and normalized position. Time zero is the **first host-queued enabled request**, not an independently captured physical CAN edge. Each excerpt covers up to the first two seconds or the end of the apply, whichever came first. There are no interpolated samples.

The samples show the lower-gain response and the start of high-gain hunting. They don't contain the full ten-second failed attempts. The summary metrics come from the complete saved reports, so their observation window differs from the excerpt. A blank settled time means settling wasn't observed before the move ended; it doesn't mean zero seconds.

## How to read the endpoint summary

The request min/max and limit-field values were decoded from **host-queued transmit records**. They establish what my helper queued, not what a second analyzer independently saw on the wire. `fixed_flow_raw` is blank for position-loop probes. `maximum_raw` and normalized percent come from booster feedback. The repeated endpoint wasn't the requested 60% target being reached: the probe deliberately terminated on a plateau.

`response_check_passed` means the subsequent small 0–5–0% check succeeded for that probe. It doesn't prove recovery from the separately induced command-loss fault.

## How to read the November summary

The new JSON is a derived record of the November 2–5 follow-up. It retains the original feedback normalization, endpoint comparisons, the candidate runout observations, and completed ID/family coverage across nine contributing discovery sessions. The 82 cases each contain fifty queued probes with matching owned echoes; partial attempts are excluded and recorded separately through their software guard events. A completed repeat supplies coverage for an interrupted case.

Times in the hold table are host-observed intervals. Neutral flow is commanded request content, not measured pressure or motor effort. The runout field's physical meaning remains unknown. Discovery's negative result means no detected response to those particular shapes; it does not establish ECU acceptance or unchanged travel after each probe. See [the narrative](../experiments/2026-11-05-remote-travel-and-message-discovery.md) before treating a number as a design specification.

## Calibration and availability

All percentages use my manually observed **320–2961 raw** span. They aren't an output-shaft millimetre calibration. Times are host timestamps, pressure/current weren't measured in these data, and the assembly wasn't under clutch load.

The manifest's filenames identify retained source files; the full raw files aren't included in this repository. Their hashes let me identify them unambiguously if I publish them later. Helper source hashes identify the files used in a run, not public Git commit IDs. I haven't imported the private working software, source captures, screenshots, or chat transcripts as part of this update.
