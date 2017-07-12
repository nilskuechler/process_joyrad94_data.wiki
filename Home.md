#  Welcome to the process_joysrad94_data wiki!
In the following the main steps of the code are explained in more detail. minor functions are not part of this wiki, but can be checked in the source code instead.

_[dealias_spectra_check_aliasing.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_check_aliasing.m)_ checks if aliasing into lower or upper bin occurred by checking if the number of bins exceeding the mean noise level at one of the boundaries equals 5 % of the number of velocity bins (signal that is indicated in red on r.h.s):
![](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/documentation_plots/example_plot_dealias_spectra_check_aliasing.jpg)

if aliasing is detected the spectrum will be dealiased by _[dealias_spectra_concetenate_spectra.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_concetenate_spectra.m)_ concatenating the considered spectrum with adjacent spectra:
![](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/documentation_plots/dealias_spectra_concetenate_spectra.jpg)

