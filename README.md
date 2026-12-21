# radar_bgt_c

A baseball thrown past a 60 GHz radar is in the air for a few tens of milliseconds. This project puts that radar on a Digilent Basys 3 and uses the FPGA to find the ball, measure it, and report it while it is still flying.

The board drives an Infineon BGT60TR13C FMCW radar shield. Every frame the FPGA configures the chip, captures one chirp on three receivers, and looks for the nearest baseball-sized target between **40 cm and 1 m**. A hit that is also moving at a thrown-ball speed is reported as **distance**, **speed**, and **azimuth**.

There is no processor, DMA, or AXI interconnect. One 100 MHz clock runs the whole design. The FPGA top is the Vivado block design `radar_bd` (`vivado/create_bd.tcl`): the RTL blocks, the Xilinx FFT 9.1, and the ILA. Simulation still uses `radar_top` with the behavioral FFT (`USE_XFFT=0`).

The bitstream in `bitstream/` is from the block-design build (Vivado 2023.1). Setup and hold are met: WNS 0.191 ns, WHS 0.020 ns.

## What the system does

Point the radar down a short lane. Calibrate an empty room with SW1. Throw a baseball through the 40 cm–1 m window. When the ball is moving at 8–60 m/s, the 7-segment display holds its distance in centimetres for 300 ms, and a Python plot on the PC draws distance, speed, angle, and a plan view of the throw.

A frame, from the FPGA’s point of view, is:

1. Start one chirp on the radar.
2. Read 128 samples from each of the three receivers.
3. Turn those samples into a range profile.
4. Keep a return only if it looks like a baseball and is flying.
5. Measure how far it is, how fast it is moving, and which way it is off boresight.
6. Show that result on the board and send it over UART.

The rest of this README walks through the hardware, then the radar itself, then each DSP step.

## Hardware

| Item | Connection |
| --- | --- |
| Board | Digilent Basys 3, `xc7a35tcpg236-1` |
| Radar | Infineon BGT60TR13C shield on Pmod JB |
| Clock | `clk` W5, 100 MHz |
| Reset | SW0 (`reset`, V17). High holds the controller in reset. |
| Calibrate | SW1 (`cal_mode`, V16). High learns an empty-room range profile. |
| SPI | JB1–JB4 and JB7: SCLK A14, MOSI A16, MISO B15, CS_N B16, RESET_N A15. 12.5 MHz, mode 0. |
| UART | `uart_tx` A18, 115200 8N1, to the Basys 3 USB-UART |
| Status | LD0 `error_flag` (SPI / chip-id / config). LD1 `overflow_err` (FIFO overflow). |
| Display | 7-segment, centimetres, or `----` when there is no target |

Connect the shield’s 3.3 V digital SPI and reset pads, not the 1.8 V MMIC pads. The radar’s 80 MHz crystal is on the shield.

Radar register values, the chirp timeline, and the module contracts are in [docs/architecture.md](docs/architecture.md), [docs/requirements.md](docs/requirements.md), [docs/hardware-contract.md](docs/hardware-contract.md), and [docs/INTERFACES.md](docs/INTERFACES.md). The Infineon datasheet and shield manual are not in this repository.

## The radar

The BGT60TR13C is a 60 GHz FMCW radar. FMCW means the transmitter does not send a short pulse. It sends a continuous wave whose frequency ramps up over time. The echo that comes back is a delayed copy of that ramp. Mixing the echo with the transmitted signal produces a **beat frequency** that is proportional to range: a farther target has a larger delay, so the two ramps differ by more hertz.

This design uses a **sawtooth** chirp:

| Parameter | Value | Why it matters |
| --- | --- | --- |
| Start / stop frequency | 58.0 → 63.5 GHz | Full 5.5 GHz bandwidth |
| Range resolution | `ΔR = c / (2B) = 2.727 cm` | One FFT bin is about 2.7 cm |
| Chirp ramp | 70 µs | Time the frequency is sweeping |
| Samples per chirp | 128 at 2 Msps | 64 µs of the ramp is digitized |
| Chirps per frame | 1 | A thrown ball crosses the window in ~30 ms; a long multi-chirp frame would miss it |
| Receivers | RX1, RX2, RX3 | Three range profiles; RX1 and RX3 also give azimuth |
| Frame period | ramp + settle ≈ 1.5 ms | About 670 frames per second |
| FIFO | Mode 3, 192 words | 128 samples × 3 ADCs, packed two 12-bit samples per 24-bit word |

A 128-point range FFT of a 5.5 GHz sweep maps bin `k` to roughly `k × 2.727 cm`. The detector only searches bins **15…37**, which is about **41 cm to 101 cm**. Closer bins are the radar’s own leakage and the near field; farther bins are outside the lane this project is built for.

### How the FPGA talks to the chip

The FPGA is the SPI master. After reset it:

1. Pulses the radar reset pin (1 ms high, 1 ms low, 1 ms high).
2. Writes a software reset and waits until the chip is idle.
3. Reads the chip id and requires the expected digital and RF identities.
4. Walks a register ROM that programs the PLL, ADC, three receivers, and Mode-3 FIFO.
5. Starts a frame, polls the FIFO status (there is no interrupt pin), and burst-reads 192 words.
6. Hands those words to the DSP chain, then starts the next frame.

SPI runs at 12.5 MHz, mode 0, MSB first. A register access is a 32-bit word: 7-bit address, a read/write bit, and 24 bits of data. The FIFO burst is 192 × 24-bit words. At 12.5 MHz that drain takes about 369 µs, which fits inside the ~1.4 ms settle time between chirps.

The unpacker (`mode3_unpack`) turns the Mode-3 packing back into time-aligned 12-bit samples for RX1, RX2, and RX3. Each ADC sample is unsigned, 0…4095.

## DSP pipeline

The pipeline runs once per chirp. One 128-point FFT core is reused three times, once for each receiver. Production uses Xilinx FFT 9.1; simulation uses the behavioral `fft128_stream`.

```
Mode-3 samples
    → DC subtract
    → 128-point range FFT × 3 RX
    → non-coherent power combine
    → optional empty-room subtract
    → nearest-bin search (40 cm–1 m)
    → CA-CFAR and baseball-size check
    → inter-frame speed
    → flying-speed gate
    → azimuth from RX1 / RX3 phase
    → 7-segment hold and UART
```

### 1. DC subtract

Each 12-bit sample is mid-scale around 2048. The controller stores the three chirps, then feeds the FFT with

```
signed_sample = sample - 2048
```

as a 16-bit value. That removes the ADC offset so the range FFT is not dominated by a DC spike in bin 0.

### 2. Range FFT

A 128-point FFT turns the beat-frequency samples of one receiver into a range spectrum. The output is complex, 16-bit real and imaginary, natural bin order. Only bins 0…63 are kept: the upper half of a real-input spectrum is the mirror image.

The same FFT engine runs three times per chirp, for RX1, then RX2, then RX3.

### 3. Non-coherent combine

For each bin the three receivers are combined by power, not by complex sum:

```
NCI[k] = |X1[k]|² + |X2[k]|² + |X3[k]|²
```

Adding powers does not need the antennas to be phase-aligned, so a target that is a little off boresight still shows up as one range peak. The complex RX1 and RX3 values at each bin are saved for the later angle step.

### 4. Empty-room subtract

Walls, the table, and the radar’s own leakage produce a repeatable range profile. With SW1 high, the FPGA averages eight empty-room profiles into a baseline. With SW1 low, each new profile has that baseline subtracted, bin by bin, and negative results are clipped to zero. While SW1 is high the display and UART report no target.

This step is optional in the sense that the rest of the chain still runs without a stored baseline; bring-up expects the empty-lane calibration.

### 5. Nearest-bin search

The detector walks bins 15…37 and looks for the **nearest** local maximum that is at or above an absolute floor. Nearest wins because the first object in the lane is the one that matters for a throw toward the radar.

Distance in centimetres is

```
distance_cm = round(k × 2.727) = (k × 2727 + 500) / 1000
```

If no bin in that window qualifies, the frame is a miss.

### 6. Noise filter: CFAR and baseball size

A peak that is merely the nearest local maximum is not enough. `noise_filter` applies two more tests.

**CA-CFAR.** Around the candidate bin the filter skips 2 guard bins on each side, then averages 4 reference bins on each side (8 cells). The candidate must be at least **4×** that reference mean, and still at or above the absolute floor. A peak that is only a little above the local clutter is rejected.

**Size.** A baseball is 7.3 cm across, about 2.7 range bins. The specular return is usually one bin; FFT spreading can reach four. The filter measures the −6 dB width of the peak (bins at least one quarter of the peak power) and keeps the hit only when that width is **1…4 bins**. A wider blob is a larger object, not a ball.

A spatial hit at this point has a distance and a peak bin. Speed is not known yet.

### 7. Inter-frame speed

There is no Doppler FFT. Speed is the change in range from one frame to the next:

```
speed_cms = (distance_n − distance_{n−1}) / Δt
```

The result is signed centimetres per second; a target moving toward the radar is negative. The tracker keeps the previous distance and the time between frames. If the spatial detector reports no target, or the gap is longer than 10 ms, the track is dropped.

The first frame of a new track has a distance but no previous range, so speed is not valid yet.

### 8. Flying-speed gate

The noise filter reports a target only when `|speed|` is between **800 and 6000 cm/s** (8…60 m/s), in either direction. That band is a thrown baseball. Stationary clutter, a slowly waving hand, and a one-frame glitch stay `no_target`.

Because the first sighting has no speed, the display stays blank until the next frame confirms that the object is flying. Range-rate still runs on the spatial hit so that next frame can measure speed.

### 9. Azimuth

At the winning range bin the FPGA takes the complex samples from RX1 and RX3. A CORDIC `atan2` gives each receiver’s phase; the difference `Δφ` is the extra path length between the two antennas. With antenna spacing `d = λ/2`,

```
θ = arcsin(Δφ / π)
```

The UART field is that angle in **tenths of a degree**. Zero is straight ahead; positive azimuth is to the right. Elevation is out of scope.

### 10. Hold, display, and UART

An accepted flying hit is copied into hold registers. The 7-segment display shows that distance for 300 ms, or `----` when there is no held hit. UART flag bit 0 stays set for the same 300 ms window. The chirp loop does not wait on this timer: the next frame still starts immediately.

UART is 115200 8N1, at most 200 Hz. Each line is:

```
S,<seq>,<dist_cm>,<speed_cms>,<angle_x10>,<flags>
```

`flags` bit 0 is target valid, bit 1 is error, bit 2 is overflow, bit 3 is speed valid.

Example: `S,1842,67,-1520,-85,9` means 67 cm, −15.20 m/s, −8.5°, valid with speed.

## Repository layout

| Path | Contents |
| --- | --- |
| `rtl/` | Synthesizable Verilog |
| `docs/Basys-3-Master.xdc` | Pin and timing constraints |
| `vivado/` | Scripts that create the project, the block design, IP, bitstream, and program the board |
| `bitstream/` | `radar_bd_wrapper.bit` (also copied to `radar_top.bit`) and the matching `.ltx` |
| `simulation/` | Icarus Verilog unit benches |
| `python/radar_plot.py` | Live distance, speed, angle, and plan-position plot |
| `reports/*.rpt` | Utilization, timing, DRC, methodology, and CDC from the `vivado_proj_vga4` route |

Generated Vivado directories are not in git. `vivado_proj`, `vivado_proj_gain`, and `vivado_proj_hold` are older local builds. Rebuild with the scripts below; the default project directory is `vivado_proj/`.

## Build

Vivado **2023.1** is required (the FFT and ILA IP were generated with that version).

```
C:\Xilinx\Vivado\2023.1\bin\vivado.bat -mode batch -source vivado/build.tcl
```

That creates `vivado_proj/`, builds the `radar_bd` block design, generates the XFFT and ILA, and writes a bitstream plus the reports under `reports/`. To use another directory:

```
set RADAR_PROJ_DIR=C:\path\to\vivado_proj_vga4
C:\Xilinx\Vivado\2023.1\bin\vivado.bat -mode batch -source vivado/build.tcl
```

## Program the board

With the Basys 3 connected and a local Vivado hardware server on port 3121:

```
C:\Xilinx\Vivado\2023.1\bin\vivado.bat -mode batch -source vivado/program_device.tcl
```

The script programs `bitstream/radar_top.bit` and loads `bitstream/radar_top.ltx` for the ILA.

## Simulate

[Icarus Verilog](https://steveicarus.github.io/iverilog/) on `PATH`:

```
powershell -File simulation/run_unit.ps1
```

Benches cover SPI frames, Mode-3 unpack, the peak window (point target, wide blob, CFAR, flying-speed gate), range-rate, angle, the UART line, and a synthetic beat inside 40–100 cm. `tb_radar_top` uses `FAST_SIM=1`.

## Plot

```
pip install pyserial matplotlib
python python/radar_plot.py
```

The script picks the Basys 3 USB-UART port. Override it with `--port COM5`. `--file capture.txt` replays a saved log instead of the live port. `python/sample_capture.txt` is a short example.

## Bring-up

1. SW0 high (reset held), SW1 low.
2. Program the FPGA.
3. Release SW0. LD0 should stay off after configuration. LD1 means the radar FIFO overflowed.
4. Point the radar at an empty lane, raise SW1 until the baseline is stored, then lower SW1.
5. Run `python/radar_plot.py`. A throw in the 40 cm–1 m window that is moving at 8–60 m/s shows distance on the 7-segment for 300 ms and a point on the plot.
