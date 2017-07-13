#  Welcome to the process_joysrad94_data wiki!
In the following the main steps of the code are explained in more detail. minor functions are not part of this wiki, but can be checked in the source code instead.

## [dealias_spectra.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra.m)

_[dealias_spectra_check_aliasing.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_check_aliasing.m)_ checks if aliasing into lower or upper bin occurred by checking if the number of bins exceeding the mean noise level at one of the boundaries equals 5 % of the number of velocity bins (Nfft) (signal that is indicated in red on r.h.s):
![](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/documentation_plots/example_plot_dealias_spectra_check_aliasing.jpg)

if aliasing is detected the spectrum will be dealiased by _[dealias_spectra_concetenate_spectra.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_concetenate_spectra.m)_ concatenating the considered spectrum with adjacent spectra:
![Figure 1](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/documentation_plots/dealias_spectra_concetenate_spectra.jpg)

the final spectrum is determined by [dealias_spectra_determine_final_spectrum.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_determine_final_spectrum.m) looking for the maximum in the spectra chain which is closest to an initial guest velocity. the initial guess velocity is taken from an adjacent bin that has already been dealiased. if no guess velocity is available, the maximum closest to 0 m/s will be used. In the final step the spectrum is centered so that the contributions of the neighboring range gates are minimized. Therefore the centre of the spectrum is shifted within ±0.25*Nfft until the minimum sum of the first and last spectral entries is found.
![](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/documentation_plots/dealias_spectra_determine_final_spectrum.jpg)

## [radar_moments.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/radar_moments/radar_moments.m)

[radar_moments.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/radar_moments/radar_moments.m) can handle uncompressed and compressed spectra. compressed spectra were pre-processed (e.g. RPG software), i.e. significant signal was identified and the noise floor was removed, which reduces the amount of data to be stored. these type of spectra are processed using [radar_moments_from_compressed_spectra.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/radar_moments/radar_moments_from_compressed_spectra.m) and [radar_moments_from_compressed_spectra_and_different_chirp_seq.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/radar_moments/radar_moments_from_compressed_spectra_and_different_chirp_seq.m), whereas the latter can handle data with different chirp sequences of JOYRAD-94.

uncompressed spectra, as shown above, are processed using [radar_moments_from_spectra.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/radar_moments/radar_moments_from_spectra.m) or [radar_moments_from_spectra_and_different_chrip_seq.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/radar_moments/radar_moments_from_spectra_and_different_chrip_seq.m). first, significant signal is identified being defined as at least 3 consecutive spectral bins that exceed the spectrum's peak noise level (henceforth "blocks"; see figure below, green crosses). in the second step, each block is extended on both sides including all following spectral bins until the signal drops below the mean noise level (figure below, black).

![](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/documentation_plots/radar_moments_from_spectra.jpg)

finally, the noise floor is subtracted from the final peak from which spectral moments are calculated:

![](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/documentation_plots/radar_moments_from_spectra_2.jpg)

the example above nicely shows some trade-offs that are made during spectral processing. the spectrum is very noise, so that parts of the main peak seem to be omitted on both sides. however, decreasing the minimum block size would probably identify noise as signal.

note that [radar_moments.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/radar_moments/radar_moments.m) includes all significant peaks into the calculation of the moments which might be different in other processing routines. however, a function to identify main peaks can be implemented at the according points of [radar_moments_from_spectra.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/radar_moments/radar_moments_from_spectra.m) or [radar_moments_from_spectra_and_different_chrip_seq.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/radar_moments/radar_moments_from_spectra_and_different_chrip_seq.m)