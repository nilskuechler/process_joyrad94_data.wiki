#  Welcome to the process_joysrad94_data wiki!
In the following some functions of the code are explained in more detail.

## _[dealias_spectra/dealias_spectra_check_aliasing.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_check_aliasing.m)_

this function checks if aliasing into lower or upper bin occurred by checking if the number of bins exceeding the mean noise level at one of the boundaries equals 5 % of the number of velocity bins (signal that is indicated in red on r.h.s):
![](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/documentation_plots/example_plot_dealias_spectra_check_aliasing.jpg)

## _[dealias_spectra_concetenate_spectra.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_concetenate_spectra.m)_

if aliasing is detected the spectrum will be dealiased by concatenating the considered spectrum with adjacent spectra:
![](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/documentation_plots/dealias_spectra_concetenate_spectra.jpg)

