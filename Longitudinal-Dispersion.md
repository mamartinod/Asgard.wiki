## Basics

To first order, longitudinal dispersion manifests by having a phase and group delay that do not line up. This means that within a bandpass, we have phase/2/pi = offset + delay/wavelength, where *delay* is the offset from the zero group delay position. To higher order, we have phase/2/pi = delay/wavelength + (a0 + a2 * (wavenumber - wavenumber_0) * * 2 + ...)

## Hi-5

The first question is: *Does Hi-5 need a dispersion corrector to account for the group to phase delay offset?* We assume a nulling bandpass of 3.4 to 4.0 microns, and a worst-case phase offset of pi. By correcting for this using delay at 3.7 microns, there will be a 0.25 radian offset at the bandpass edges, which is equivalent to 150nm. This is a factor of 2 worse than the the requirements set out for just the RMS offset in Martinache and Ireland (2018), meaning Naievely that only half the bandpass is useable for 100% of the time, with the full bandpass useable for 50% of the time. This implies that a longitudinal dispersion corrector is useful, but not completely essential and should not be used unless it has a throughput of more than ~80%. Note that the null depth would still be 0.016 (i.e. theta^2/4), which is enough to make just about all Hi-5 observations background-limited. 

We can be more quantitative by discussing the idea of kernel-null bias, or more importantly, the uncertainty in kernel-null bias (which is, equivalently, the uncertainty in Bracewell chopped null bias). Let us assume that the fringe tracking RMS is known to within 10%. Following Ireland (2013), the kernel-null due to the phase error is the sum of the average of terms of two kinds:

sys_1^2 * sys_2, and phase_rms^2 * sys_2

This means that the dominant systematic contrast limit is 0.1 * phase_rms^2 * sys_2. If we have a design requirement of 2e-6 for systematic kernel error, and an assumption that we can get 40nm phase_rms from Heimdallr tracking (half Gravity due to half latency), then the systematic phase error requirement becomes 0.005 radians, which is 3nm or 0.3 degrees. Although this requirement could be expressed as an RMS over all baselines, it is still a factor of 50 smaller than the no-LDC number above.

A second question is: *Does Hi-5 need a dispersion corrector to account for the phase curvature over the bandpass*? To answer this, we will to assume a 50m pathlength difference (half of the maximum). As can be seen below, deep nulls will only be possible in sub-bandpasses for normal air path differences.

![Hi5-50m-mgf2](https://user-images.githubusercontent.com/6889349/178135326-1cd74686-2fcc-48ec-b2f0-63517a764854.png)

![Hi5-50m-mgf2-restricted](https://user-images.githubusercontent.com/6889349/178135800-8fff1cd4-8c2f-4e79-8fd3-3918fe17c50d.png)

The final and third question becomes: *Is a single-glass LDC good enough?* Not only does the glass need to remove phase curvature, but the glass has to simultaneously correct for phase curvature and the group to phase delay offset. It can do this by moving into position to correct for curvature, then making a small offset to correct for the group to phase delay offset. Based on the plot above, this is clearly not possible for the full 3.4 to 4 micron bandpass.

## BIFROST

We can use the same code used for Heimdallr for an R~50 mode of BIFROST in J (see below, from [vlti_dispersion.py](https://github.com/mamartinod/Asgard/blob/main/scripts/vlti_dispersion.py)). It is clear that an LDC is required in this case. 2.01mm of ZnSe glass is needed in J per 100m of air. 

![BIFROST_J_phase](https://user-images.githubusercontent.com/6889349/178108932-4d6e0af9-f9e5-456b-b587-969a80e3eb74.png)

Correcting Y (which is difficult due to low throughput etc) through to H also works just fine at R~50 with 1.97mm of ZnSe glass path difference per 100m of air.

![BIFROST_all_phase](https://user-images.githubusercontent.com/6889349/178109248-fdb4bc66-b97a-4a76-a284-ccd98ee1233c.png)

Note that the -D octave-spanning coating from Thorlabs has only 1% reflectivity per surface, for 4% overall loss, which isn't too bad. Potentially ZnSe could work for YJHK, but the AR coating is a problem (easier if Y is removed!). This is different than the original Heimdallr calculations, which were at R=10 and not R=50. N-SF11 could also work for YJH, but not K as well (needs a total glass thickness of ~15mm, which loses ~20% at the long end of K just from internal transmission). 

## Heimdallr

If Heimdallr operates without an LDC, then the calculations done at the time of the Australian LIEF proposal apply. They've been updated, and at 100m of air path difference, the visibility is 0.837. Phase differences with and without an LDC, after optimising the delay to maximise average visibility, are:


![K_only](https://user-images.githubusercontent.com/6889349/185727111-88a0b9ac-3477-4d41-84c5-6159dc33030f.jpg)




