## Basics

To first order, longitudinal dispersion manifests by having a phase and group delay that do not line up. This means that within a bandpass, we have phase/2/pi = offset + delay/wavelength, where *delay* is the offset from the zero group delay position. To higher order, we have phase/2/pi = delay/wavelength + (a0 + a2 * (wavenumber - wavenumber_0) * * 2 + ...)

## Hi-5

The first question is: does Hi-5 need a dispersion corrector to account for the group to phase delay offset? We assume a nulling bandpass of 3.4 to 4.0 microns, and a worst-case phase offset of pi. By correcting for this using delay at 3.7 microns, there will be a 0.25 radian offset at the bandpass edges, which is equivalent to 150nm. This is a factor of 2 worse than the the requirements set out for just the RMS offset in Martinache and Ireland (2018), meaning Naievely that only half the bandpass is useable for 100% of the time, with the full bandpass useable for 50% of the time. This implies that a longitudinal dispersion corrector is useful, but not completely essential and should not be used unless it has a throughput of more than ~80%.