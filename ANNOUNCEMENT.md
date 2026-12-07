# We're Building a Chip: Our Entry for the Jane Street Protocol Emulator ASIC Competition

Jane Street just dropped a challenge we can't ignore: design an open-source, general-purpose protocol emulator ASIC, and the best designs get fabricated on real silicon. We're in. And we're not entering to participate. We're entering to win.

## The challenge

The goal is a tiny, reprogrammable chip that "bit-bangs" hardware protocols in firmware: a small CPU whose instruction set is built for reading pins, writing pins, counting cycles, and hitting timing precisely. Think RP2040 PIO or TI's PRU cores, rethought from scratch.

The baseline is UART, SPI, and I2C. The stretch goals are low-speed USB and 10Mbit Ethernet. JTAG, SWD, PS/2, and CAN are fair game too. The hard constraint is that it all has to fit in an 8x4 Tiny Tapeout allocation on IHP's 130nm CMOS5L process. That's 32 tiles, roughly 1.0 mm², and about 32K logic cells. Jane Street plans to tape out around four winning designs on the March 2027 shuttle.

Deadline: January 18th, 2027, 11:59pm AoE.

## Why we think we can win

Jane Street said what they're looking for: unique functionality, novel design and verification methods, and designs that make the most of the area. Our plan targets each of those.

1. **An ISA built for timing, not just I/O.** Cycle-exact instructions, wait-on-pin and wait-on-count primitives, and side-set pin control, so a protocol's timing lives in the program rather than in hard-wired logic. New protocols after fabrication are a firmware change.

2. **Spend the area on things that matter.** SRAM macros for instruction memory instead of flip-flops, multiple lightweight state machines sharing a compact datapath, and synthesis plus place-and-route from week one so we never get surprised by routing or timing.

3. **Verification as a headline feature.** Jane Street says verification will be one of the most important parts of AI-assisted chip design going forward. We agree. Our flow will combine:
   - formal properties on the core and pin timing
   - constrained-random testing against reference protocol models
   - firmware-level tests that run real UART/SPI/I2C transactions against simulated devices
   - FPGA bring-up before we commit to the ASIC flow
   - AI-assisted test generation, with every result checked by the tools, not taken on trust

4. **Going after the stretch goals.** UART, SPI, and I2C get us in the door. Low-speed USB is where we'll show the architecture is actually flexible.

## Building in public

The competition encourages open development, so we're doing it in the open from day one. The repo, the architecture decisions, and the test results, failures included, will all be public at https://github.com/verdantbloom/protocol-emulator-asic.

## Roadmap

- **December:** ISA spec, cycle-accurate simulator, UART TX out of a pin (the official "hello world")
- **Late December:** Programmable core in RTL, SPI and I2C firmware, first full RTL-to-GDS run on the Tiny Tapeout template
- **Early January:** FPGA validation, formal and random verification, SRAM integration, area and timing closure
- **Mid January:** Stretch protocols (USB LS first), documentation, demo firmware, precheck clean
- **January 18:** Submit

## Follow along / join us

We'll post progress updates here and on this repo. If you're a hardware or verification engineer and want to help, contact us by opening an issue here or find us in the Tiny Tapeout Discord competitions channel.

See you in silicon.

— verdantbloom

*Competition details: https://blog.janestreet.com/protocol-emulator-asic-competition/*
