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

## [dealias_spectra_vm_column_qualitiy_check.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_vm_column_quality_check/dealias_spectra_vm_column_qualitiy_check.m)

after [dealias_spectra.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra.m) is done, a final check is conducted to make sure, that the "correct" spectrum was chosen during the dealiasing. if not, then the mean Doppler velocity (vm) will be shifted by an integer multiple of two times the Nyquist velocity (vn), e.g. in the example above vn is approximately 4.5 m/s and the finally determined vm is approximately -2.5 m/s. in case of strong updrafts and a missing initial guess velocity, the "correct" spectrum could be the one centred aroung 6.5 m/s. the difference equals 2*vn. to correct such false selections [dealias_spectra_vm_column_qualitiy_check.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_vm_column_quality_check/dealias_spectra_vm_column_qualitiy_check.m) compares each time step (i.e. a vertical "column" of data) with adjacent columns. an example of wrongly dealisased data is shown in the figure below. clearly evident are columns with too large or too small vm:

![](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/documentation_plots/dealias_spectra_vm_column_qualitiy_check.jpg)

several processing steps are executed consecutively to correct wrongly dealiased data. the following functions are executed consecutively and are based on the same principle:
1. [dealias_spectra_vm_cloumn_quality_check_single_columns.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_vm_column_quality_check/dealias_spectra_vm_cloumn_quality_check_single_columns.m)
2. [dealias_spectra_vm_cloumn_quality_check_double_columns.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_vm_column_quality_check/dealias_spectra_vm_cloumn_quality_check_double_columns.m)
3. [dealias_spectra_vm_cloumn_quality_check_all_columns.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_vm_column_quality_check/dealias_spectra_vm_cloumn_quality_check_all_columns.m)

at first isolated columns are corrected by [dealias_spectra_vm_cloumn_quality_check_single_columns.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_vm_column_quality_check/dealias_spectra_vm_cloumn_quality_check_single_columns.m) conducting the following steps which consider only data in the lowest 2 km (also illustrated in figure below):

* for each data point P(i,j) (i = range_index, j = time_index) determine the difference to its successive point in time P(i,j+1), i.e. D(i,j) = P(i,j+1) - P(i,j)
* calculate the absolute value of the mean difference at each time index j, i.e. DM(j) = abs( mean( D(:,j) ) ) (blue line in figure below)
* identify all values (yellow crosses) which are above the peak noise (after Hildebrand-Sekon) of this signal (red line)
* find all blocks with consecutive values above peak noise
* the final step in functions 1-3 above is slightly different: (1) identifies and corrects isolated wrongly dealiased columns (purple circles) (2) identifies and corrects isolated blocks of two columns that are wrongly dealiased. (3) corrects first peak of the time series and then starts repeats the procedure until all peaks are below peak noise level or some empirical thresholds are exceeded

![](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/documentation_plots/dealias_spectra_vm_column_qualitiy_check_single_columns.jpg)

when the wrongly dealiased columns are found, vm in each bin is compared to the adjacent (in time, i.e. j-1 and j+1) bins and are then shifted by a multiple integer k of vn so that the differences to the adjacent bins are minimized. all other spectral moments are not affected by a false selection of the main peak, as the reflectivity is just the integral of spectrum and spectral width, skewness, and kurtosis depend only on the reflectivity and the difference between each significant spectral bin to vm, which are all shifted by the same value k*vn.

the final check is performed by (4) [dealias_spectra_vm_cloumn_quality_check_mean_column_values.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_vm_column_quality_check/dealias_spectra_vm_cloumn_quality_check_mean_column_values.m) which compares the mean of vm for each column to the mean values of its adjacent columns. if the difference exceeds an empirical thresholds, the column is corrected as explained in the paragraph above.

the figure below shows the resulting corrections. the correction works in most of the cases, however, can also fail or correct actual "correct" columns. nevertheless, the latter is rarely the case. especially in very turbulent cases, such as shown here, the procedure might fail. the corrections are stored in the variable "MinVel_Correction" in the netcdf files, so that they can be reversed in case systematic errors will be found at some point.
![](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/documentation_plots/dealias_spectra_vm_column_qualitiy_check_2.jpg)

# function dependencies
* [process_joyrad94_data/call_process_joyrad94_data.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/call_process_joyrad94_data.m)

    * [process_joyrad94_data/process_joyrad94_data.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/process_joyrad94_data.m)

        * [process_joyrad94_data/read_write/read_netcdf_v1.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/read_write/read_netcdf_v1.m)
        * [process_joyrad94_data/read_write/read_lv1_v1.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/read_write/read_lv1_v1.m)
        * [process_joyrad94_data/read_write/read_lv0_v2.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/read_write/read_lv0_v2.m)
        * [process_joyrad94_data/read_write/read_lv1_v2.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/read_write/read_lv1_v2.m)
        * [process_joyrad94_data/dealias_spectra/dealias_spectra.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra.m)

            * [process_joyrad94_data/dealias_spectra/dealias_spectra_varargin_check.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_varargin_check.m)
            * [process_joyrad94_data/dealias_spectra/dealias_spectra_get_range_index.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_get_range_index.m)
            * [process_joyrad94_data/dealias_spectra/dealias_spectra_check_aliasing.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_check_aliasing.m)

                * [process_joyrad94_data/dealias_spectra/dealias_spectra_get_range_index.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_get_range_index.m)
                * [process_joyrad94_data/radar_moments/hildebrand_sekon.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/radar_moments/hildebrand_sekon.m)


            * [process_joyrad94_data/spike_filter/spectra_spike_filter_high_res_mode.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/spike_filter/spectra_spike_filter_high_res_mode.m)
            * [process_joyrad94_data/radar_moments/radar_moments.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/radar_moments/radar_moments.m)

                * [process_joyrad94_data/radar_moments/radar_moments_from_compressed_spectra.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/radar_moments/radar_moments_from_compressed_spectra.m)
                * [process_joyrad94_data/radar_moments/radar_moments_from_compressed_spectra_and_different_chirp_seq.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/radar_moments/radar_moments_from_compressed_spectra_and_different_chirp_seq.m)
                * [process_joyrad94_data/radar_moments/radar_moments_from_spectra.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/radar_moments/radar_moments_from_spectra.m)
                * [process_joyrad94_data/radar_moments/radar_moments_from_spectra_and_different_chrip_seq.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/radar_moments/radar_moments_from_spectra_and_different_chrip_seq.m)

            * [process_joyrad94_data/dealias_spectra/dealias_spectra_find_cloud_layers.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_find_cloud_layers.m)

                * [process_joyrad94_data/dealias_spectra/dealias_spectra_get_range_index.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_get_range_index.m)

                * [process_joyrad94_data/radar_moments/radar_moments.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/radar_moments/radar_moments.m)

                    * [process_joyrad94_data/radar_moments/radar_moments_from_compressed_spectra.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/radar_moments/radar_moments_from_compressed_spectra.m)
                    * [process_joyrad94_data/radar_moments/radar_moments_from_compressed_spectra_and_different_chirp_seq.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/radar_moments/radar_moments_from_compressed_spectra_and_different_chirp_seq.m)
                    * [process_joyrad94_data/radar_moments/radar_moments_from_spectra.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/radar_moments/radar_moments_from_spectra.m)
                    * [process_joyrad94_data/radar_moments/radar_moments_from_spectra_and_different_chrip_seq.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/radar_moments/radar_moments_from_spectra_and_different_chrip_seq.m)

            * [process_joyrad94_data/dealias_spectra/dealias_spectra_find_nonaliased_bin.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_find_nonaliased_bin.m)
            * [process_joyrad94_data/dealias_spectra/dealias_spectra_write_tempmoments_to_finalmoments.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_write_tempmoments_to_finalmoments.m)
            * [process_joyrad94_data/dealias_spectra/dealias_spectra_from_idxA_to_idxB.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_from_idxA_to_idxB.m)

        * [process_joyrad94_data/dealias_spectra/dealias_spectra_vm_column_quality_check/dealias_spectra_vm_column_qualitiy_check.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_vm_column_quality_check/dealias_spectra_vm_column_qualitiy_check.m)  
        * [process_joyrad94_data/radar_moments/radar_moments.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/radar_moments/radar_moments.m)
        * [process_joyrad94_data/read_write/write_joyrad94_data_2_nc.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/read_write/write_joyrad94_data_2_nc.m)
        * [process_joyrad94_data/read_write/write_joyrad94_data_2_nc_compact.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/read_write/write_joyrad94_data_2_nc_compact.m)




* [process_joyrad94_data/dealias_spectra/dealias_spectra_vm_column_quality_check/dealias_spectra_vm_column_qualitiy_check.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_vm_column_quality_check/dealias_spectra_vm_column_qualitiy_check.m)
    * [process_joyrad94_data/dealias_spectra/dealias_spectra_vm_column_quality_check/dealias_spectra_vm_cloumn_quality_check_single_columns.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_vm_column_quality_check/dealias_spectra_vm_cloumn_quality_check_single_columns.m)
    * [process_joyrad94_data/dealias_spectra/dealias_spectra_vm_column_quality_check/dealias_spectra_vm_cloumn_quality_check_double_columns.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_vm_column_quality_check/dealias_spectra_vm_cloumn_quality_check_double_columns.m)
    * [process_joyrad94_data/dealias_spectra/dealias_spectra_vm_column_quality_check/dealias_spectra_vm_cloumn_quality_check_all_columns.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_vm_column_quality_check/dealias_spectra_vm_cloumn_quality_check_all_columns.m)
    * [process_joyrad94_data/dealias_spectra/dealias_spectra_vm_column_quality_check/dealias_spectra_vm_cloumn_quality_check_mean_column_values.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_vm_column_quality_check/dealias_spectra_vm_cloumn_quality_check_mean_column_values.m)
    * [process_joyrad94_data/dealias_spectra/dealias_spectra_vm_column_quality_check/dealias_spectra_vm_cloumn_quality_check_flag_data.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/dealias_spectra/dealias_spectra_vm_column_quality_check/dealias_spectra_vm_cloumn_quality_check_flag_data.m)




* [process_joyrad94_data/radar_moments/radar_moments.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/radar_moments/radar_moments.m)
    * [process_joyrad94_data/radar_moments/radar_moments_from_compressed_spectra.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/radar_moments/radar_moments_from_compressed_spectra.m)
    * [process_joyrad94_data/radar_moments/radar_moments_from_compressed_spectra_and_different_chirp_seq.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/radar_moments/radar_moments_from_compressed_spectra_and_different_chirp_seq.m)
    * [process_joyrad94_data/radar_moments/radar_moments_from_spectra.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/radar_moments/radar_moments_from_spectra.m)
    * [process_joyrad94_data/radar_moments/radar_moments_from_spectra_and_different_chrip_seq.m](https://github.com/nilskuechler/process_joysrad94_data/blob/master/process_joyrad94_data/radar_moments/radar_moments_from_spectra_and_different_chrip_seq.m)