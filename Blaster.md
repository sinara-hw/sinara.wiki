# Overview

[Sayma RTM](Sayma) is designed to operate at DAC clock speeds up to 2.4 GSPS, allowing the direct synthesis of digitally modulated tones out to ~3.4 GHz (in the third Nyquist zone), with higher frequencies accessible using an analog upconversion stage.  For applications in superconducting qubits, where typical frequencies are in the 4-10 GHz range, it would be advantageous to have the ability to perform direct synthesis with pulse shaping/modulation done in the digital domain.  

Analog Devices has come out with a new set of chips (AD916x) which support output update rates of 12 GSPS, with instantaneous bandwidths of >1 GHz and a variety of interpolation factors. These are suitable for direct synthesis of signals with frequencies up to ~9-10 GHz (depending on how much power one needs) using mix mode, same principle as the AD9154. These capabilities would allow fully digital modulation and direct output of shaped/modulated signals with frequencies and bandwidths relevant for superconducting qubit experiments. The phase noise performance is somewhat better than that of the AD9154 as well. This could be a huge boon for scaling sc qubit systems, as it would dramatically reduce the physical size and complexity of the classical control infrastructure (no more external modulators, fewer filters, no more bulky generators, etc).

One could fit 4 single-channel DACs on a new RTM board (4 lanes each at 10 Gbps gives 1 GHz instantaneous bandwidth, use 6x interpolation, 6 GHz DAC clock, 12 GSPS output update) for use with the existing Sayma AMC. Resource usage on the AMC FPGA should be similar (~double the data rate per channel but half the number of channels). One could also add an ADC if desired, e.g. a 500 MSPS 4-channel ADC (e.g. AD9694) for qubit readout signals (this would still require an external demodulation circuit).

Another alternative would be to use [RFSoCs]((https://www.xilinx.com/products/silicon-devices/soc/rfsoc.html)) which have been announced by Xilinx, which contain DACs and ADCs integrated directly on chip with the FPGA fabric.  Full performance specifications are not yet known, but these have the potential to dramatically simplify board layout and reduce latency for feedback operations.  

# Status

This project is not funded and a specification has not been finalized.  Input is desired from interested groups.  

# Desired performance

* **Frequencies** - generally 4-10 GHz should cover the desired range.  Some users may be satisfied with 4-8 GHz.  
* **Instantaneous bandwidth** - 1 GHz is the minimum number one should shoot for, higher is better.  
* **Latency** - as low as possible for feedback applications.  For comparison, the state of the art from Zurich Instruments offers approximately 1.1 us loop time from the start of a readout pulse being digitized to the start of a feedback pulse being emitted at the analog front end.  Given that integration times for the signal are ~300 ns, any design should aim for ~700 ns or better total latency, including ADC, FPGA decision/logic, and DAC latencies.  This may be challenging with JESD204B.
* **Resolution** - many groups are happy with 10-bit resolution, 12-bit or 14-bit would be nice, 16-bit is probably overkill but if it's available with equivalent other parameters (latency/bandwidth/frequency) it might be nice to have the additional resolution.
