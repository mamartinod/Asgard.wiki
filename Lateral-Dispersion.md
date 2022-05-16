Using [optics tools](https://github.com/mikeireland/opticstools), we can examine the ability of a glass pair to match atmospheric dispersion. We note that the power of the two glass wedges need to have a matched (n-1) at the central wavelength in order to be zero dispersion. There is then a simple scaling factor to match the (n-1) of air the best. 

`import opticstools as ot`

`wave = np.linspace(1, 1.33, 100)`

`nm1 = ot.nm1_air(wave, 20, 90000, 0.2, 430)`

`n1_znse = (ot.nglass(wave, 'znse')-1)/(ot.nglass(wave[50], 'znse')-1)`

`n1_mgf2 = (ot.nglass(wave, 'mgf2')-1)/(ot.nglass(wave[50], 'mgf2')-1)`

`plt.plot(wave, nm1 -  nm1[50])`

`plt.plot(wave, (n1_znse - n1_mgf2)/20000)`

The wedge is therefore of order 20,000/M (m is magnification) times smaller than the air wedge.

