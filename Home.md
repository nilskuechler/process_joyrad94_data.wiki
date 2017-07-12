#  Welcome to the process_joysrad94_data wiki!
In the following some functions of the code are explained in more detail.

## _[dealias_spectra/dealias_spectra_check_aliasing.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/documentation_plots/example_plot_dealias_spectra_check_aliasing.jpg)_

this function checks if aliasing into lower or upper bin occurred by checking if the number of bins exceeding the peak noise level at one of the boundaries equals 5 % of the number of velocity bins (signal that is indicated in red n l.h.s):
![example_plot_dealias_spectra_check_aliasing](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/documentation_plots/example_plot_dealias_spectra_check_aliasing.jpg)