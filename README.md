# OFDM Transmitter in Verilog, verified against a Python golden model

A 64-point OFDM transmitter (QPSK, 48 data + 4 pilot carriers, 16-sample cyclic prefix, sync + channel-estimation preamble) written in Verilog, checked against a fixed-point Python model, and driven through a Python receiver to measure BER vs SNR.

**Status: simulation only. No FPGA board, no Vivado timing closure, no over-the-air test.**

## Reported results

The uploaded project includes a saved report for 250 data symbols and 300 noise trials per SNR point. It reports a 20,160-sample bit-exact RTL/model comparison, 71.2 dB SQNR, and AWGN BER of 9.26e-5 at 12 dB Es/N0. These are results reported by supplied artifacts and have not been independently rerun for this repository. See `docs/verification.md` for the verification record and `docs/results.txt` for the full table.

The supplied report also includes BER results under a simulated 3-tap multipath channel, sync-miss counts, an equalized constellation, and a spectrum plot. These are simulations, not measurements.

## Resource estimate

The supplied `docs/synth_stat.txt` reports 3,729 LUT6 cells, 2,089 FDRE, and 4 DSP48E1 cells. This is an archived generic Yosys `synth_xilinx` estimate, not Vivado implementation or timing closure.

## Limitations

- Not real-time: one shared butterfly, about 340 cycles per 80-sample symbol.
- RTL implements the transmitter only; the receiver is Python and uses RTL output samples.
- Fixed-point Q1.15 arithmetic. Channel tests are simulations, not measurements.

## Run

```sh
# Install Icarus Verilog and Python packages numpy, scipy, matplotlib
make all
make synth  # optional; requires yowasp-yosys
```

See `docs/verification.md` for what was checked for publication.

## Layout

- `rtl/`: Verilog transmitter and 64-point IFFT
- `tb/`: self-checking Verilog testbench
- `model/`: Python fixed-point reference model and vector generator
- `rx/`: Python receiver and BER sweep
- `docs/`: supplied result plots, text and synthesis report

## Next steps

Vitis HLS comparison, Vivado implementation with timing/utilization, pipelined FFT, PlutoSDR/RFSoC over-the-air test, and Verilog receiver are not done.

CV line: "OFDM transceiver (QPSK, 64-FFT): Verilog transmitter with fixed-point Python reference model; supplied artifacts report bit-exact comparison (SQNR 71.2 dB) and Python receiver BER evaluation. Simulation only; results not independently rerun for this repository."
