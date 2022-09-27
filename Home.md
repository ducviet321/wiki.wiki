WERA HF Radar Software - Fortran Programs Documentation
Software news:
   1.	New software features can be found in the	[WERA News](http://192.168.1.74/~wera/Wera_News.shtml)	 	06-January-2020
Basic set-up:	Software revision	Document revision
   1.	Configuration files that live in	[/home/wera/etc](http://192.168.1.74/~wera/live_in_etc.shtml)	 	06-January-2020
   2.	Common configuration file	[params.cfg](http://192.168.1.74/~wera/Params_cfg.shtml)	 	06-January-2020
   3.	Defining the measurement grid	[Make_Grid](http://192.168.1.74/~wera/Make_Grid.shtml)	[V 1.3.0](http://192.168.1.74/~wera/history_Make_Grid.shtml)	06-January-2020
   4.	MIMO configuration set-up	[Configure_MIMO](http://192.168.1.74/~wera/Configure_MIMO.shtml)	[V 1.1.0](http://192.168.1.74/~wera/history_Configure_MIMO.shtml)	06-January-2020
   5.	MIMO Phase from Bragg echoes	[Plott_WERA_Sort_Bragg_Phases](http://192.168.1.74/~wera/Plott_WERA_Sort_Bragg_Phases.shtml)	[V 1.1.0](http://192.168.1.74/~wera/history_Plott_WERA_Sort_Bragg_Phases.shtml)	06-January-2020
   6.	F_err_MIMO statistics	[Process_F_err_MIMO](http://192.168.1.74/~wera/Process_F_err_MIMO.shtml)	[V 1.0.0](http://192.168.1.74/~wera/history_Process_F_err_MIMO.shtml)	06-January-2020
Calibration and tests:	Software revision	Document revision
   1.	Process and display calibration measurements	[Plott_WERA_Cal_lsq](http://192.168.1.74/~wera/Plott_WERA_Cal_lsq.shtml)	[V 1.6.0](http://192.168.1.74/~wera/history_Plott_WERA_Cal_lsq.shtml)	06-January-2020
   2.	Visualize Backscatter Spectra (Antennas)	[Plott_WERA_Sort_RCs](http://192.168.1.74/~wera/Plott_WERA_Sort_RCs.shtml)	[V 3.3.1](http://192.168.1.74/~wera/history_Plott_WERA_Sort_RCs.shtml)	06-January-2020
   3.	Remove wrong calibration data and apply new ones, shrink file size	[Modify_WERA_SORT](http://192.168.1.74/~wera/Modify_WERA_SORT.shtml)	[V 1.5.0](http://192.168.1.74/~wera/history_Modify_WERA_SORT.shtml)	06-January-2020
   4.	Process and display cross-calibration measurements	[Plott_WERA_Cross_Cal_lsq](http://192.168.1.74/~wera/Plott_WERA_Cross_Cal_lsq.shtml)	[V 2.3.0](http://192.168.1.74/~wera/history_Plott_WERA_Cross_Cal_lsq.shtml)	06-January-2020
   5.	Process Full Calibration measurements	[WERA_FullCal_lsq](http://192.168.1.74/~wera/WERA_FullCal_lsq.shtml)	[V 1.2.0](http://192.168.1.74/~wera/history_WERA_FullCal_lsq.shtml)	06-January-2020
   6.	Display Full Calibration measurements	[Plott_WERA_FullCal](http://192.168.1.74/~wera/Plott_WERA_FullCal.shtml)	[V 1.1.0](http://192.168.1.74/~wera/history_Plott_WERA_FullCal.shtml)	06-January-2020
   7.	Plot a beam forming pattern based on a known ship echo	[Plott_WERA_Sort_AntDiagram](http://192.168.1.74/~wera/Plott_WERA_Sort_AntDiagram.shtml)	[V 1.8.1](http://192.168.1.74/~wera/history_Plott_WERA_Sort_AntDiagram.shtml)	06-January-2020
Radial components of current field (Beam Forming), requires a linear array:	Software revision	Document revision
   1.	Gridded spectra (.SPEC / .SPEC2) -> Radial component of current / wave (.crad, .wrad)	[wera16_spec_cwrad](http://192.168.1.74/~wera/wera16_spec_cwrad.shtml)	[V 4.10.1](http://192.168.1.74/~wera/history_wera16_spec_cwrad.shtml)	06-January-2020
Radial components of current field (Beam Forming), requires a linear array,
including RFI reduction:	Software revision	Document revision
   1.	SORT data (.SORT) -> Gridded spectra (.SPEC)	[wera16_grid_rfi](http://192.168.1.74/~wera/wera16_grid_rfi.shtml)	[V 7.5.1](http://192.168.1.74/~wera/history_wera16_grid_rfi.shtml)	06-January-2020
   2.	USORT data (.USORT) -> Gridded spectra (.SPEC)	[wera16_grid_ol](http://192.168.1.74/~wera/wera16_grid_ol.shtml)	[V 5.5.2](http://192.168.1.74/~wera/history_wera16_grid_ol.shtml)	06-January-2020
   3.	Raw data (.SORT) -> Radial component of current (.RAD_beam)	[wera16_beam](http://192.168.1.74/~wera/wera16_beam.shtml)	[V 4.3.1](http://192.168.1.74/~wera/history_wera16_beam.shtml)	06-January-2020
   4.	Gridded spectra (.SPEC / .SPEC2) -> Radial component of current / wave (.crad, .wrad)	[wera16_spec_cwrad_rfi](http://192.168.1.74/~wera/wera16_spec_cwrad_rfi.shtml)	[V 4.10.1](http://192.168.1.74/~wera/history_wera16_spec_cwrad_rfi.shtml)	06-January-2020
Radial components of current field (Direction Finding), requires a linear or square array:	Software revision	Document revision
   1.	Linear array	wera16_dir	 	not available
   2.	Square array	[wera4_dir](http://192.168.1.74/~wera/wera4_dir.shtml)	[V 1.7.1](http://192.168.1.74/~wera/history_wera4_dir.shtml)	06-January-2020
Combine radial components (.crad) -> 2-dim current map:	Software revision	Document revision
   1.	Combine radial components of current (handles all data formats)	[rad2uv](http://192.168.1.74/~wera/rad2uv.shtml)	[V 2.4.0](http://192.168.1.74/~wera/history_rad2uv.shtml)	06-January-2020
Combine 2nd-order sidebands (.wrad) -> wave map:	Software revision	Document revision
   1.	Combine radial components of waves	[wrad2uv](http://192.168.1.74/~wera/wrad2uv.shtml)	[V 3.5.1](http://192.168.1.74/~wera/history_wrad2uv.shtml)	06-January-2020
Presentation of results:	Software revision	Document revision
   1.	Plott sites, GDOP, currents, etc.	[Plott_UV](http://192.168.1.74/~wera/Plott_UV.shtml)	[V 2.4.2](http://192.168.1.74/~wera/history_Plott_UV.shtml)	06-January-2020
   2.	Visualize Radial Backscatter Spectra (select Beams, Range)	[Plott_WERA16_SORT](http://192.168.1.74/~wera/Plott_WERA16_SORT.shtml)	[V 3.3.1](http://192.168.1.74/~wera/history_Plott_WERA16_SORT.shtml)	06-January-2020
   3.	Visualize Gridded Backscatter Spectra (select Grid Points)	[Plott_WERA16_Grid](http://192.168.1.74/~wera/Plott_WERA16_grid.shtml)	[V 4.3.0](http://192.168.1.74/~wera/history_Plott_WERA16_Grid.shtml)	06-January-2020
   4.	Process and display normal measurements (select Antenna, Range)	[Plott_WERA_Sort](http://192.168.1.74/~wera/Plott_WERA_Sort.shtml)	[V 3.3.0](http://192.168.1.74/~wera/history_Plott_WERA_Sort.shtml)	06-January-2020
   5.	Visualize Backscatter Spectra (Antennas)	[Plott_WERA_Sort_RCs](http://192.168.1.74/~wera/Plott_WERA_Sort_RCs.shtml)	[V 3.3.1](http://192.168.1.74/~wera/history_Plott_WERA_Sort_RCs.shtml)	06-January-2020
   6.	Visualize Backscatter Spectra (Antennas)	[Plott_WERA_Sort_RCs_Gain](http://192.168.1.74/~wera/Plott_WERA_Sort_RCs_Gain.shtml)	[V 3.3.1](http://192.168.1.74/~wera/history_Plott_WERA_Sort_RCs_Gain.shtml)	06-January-2020
   7.	Visualize Backscatter Spectra (Beams)	[Plott_WERA_Sort_RCs_Beam](http://192.168.1.74/~wera/Plott_WERA_Sort_RCs_Beam.shtml)	[V 3.3.1](http://192.168.1.74/~wera/history_Plott_WERA_Sort_RCs_Beam.shtml)	06-January-2020
   8.	Visualize Backscatter Spectra (Beams) with RFI reduction	[Plott_WERA_Sort_RCs_Beam_rfi](http://192.168.1.74/~wera/Plott_WERA_Sort_RCs_Beam_rfi.shtml)	[V 3.3.1](http://192.168.1.74/~wera/history_Plott_WERA_Sort_RCs_Beam_rfi.shtml)	06-January-2020
   9.	Visualize Backscatter Spectra (Beams) with RFI signal	[Plott_WERA_Sort_RCs_Beam_2rfi](http://192.168.1.74/~wera/Plott_WERA_Sort_RCs_Beam_2rfi.shtml)	[V 3.3.1](http://192.168.1.74/~wera/history_Plott_WERA_Sort_RCs_Beam_2rfi.shtml)	06-January-2020
   10.	Visualize Backscatter Spectra (Beams)	[Plott_WERA_Sort_Ang_Beam](http://192.168.1.74/~wera/Plott_WERA_Sort_Ang_Beam.shtml)	[V 3.3.1](http://192.168.1.74/~wera/history_Plott_WERA_Sort_Ang_Beam.shtml)	06-January-2020
  10.	Visualize Backscatter Spectra (permanent measurements, Antennas)	[Plott_WERA_USort_RCs](http://192.168.1.74/~wera/Plott_WERA_USort_RCs.shtml)	[V 3.3.1](http://192.168.1.74/~wera/history_Plott_WERA_USort_RCs.shtml)	06-January-2020
  11.	Visualize Backscatter Spectra (permanent measurements, Beams)	[Plott_WERA_USort_RCs_Beam](http://192.168.1.74/~wera/Plott_WERA_USort_RCs_Beam.shtml)	[V 3.3.1](http://192.168.1.74/~wera/history_Plott_WERA_USort_RCs_Beam.shtml)	06-January-2020
  12.	Visualize Backscatter Spectra (permanent measurements, Beams) with RFI reduction	[Plott_WERA_USort_RCs_Beam_rfi](http://192.168.1.74/~wera/Plott_WERA_USort_RCs_Beam_rfi.shtml)	[V 3.3.1](http://192.168.1.74/~wera/history_Plott_WERA_USort_RCs_Beam_rfi.shtml)	06-January-2020
  13.	Visualize Backscatter Spectra (permanent measurements, Beams) with RFI signal	[Plott_WERA_USort_RCs_Beam_2rfi](http://192.168.1.74/~wera/Plott_WERA_USort_RCs_Beam_2rfi.shtml)	[V 3.3.1](http://192.168.1.74/~wera/history_Plott_WERA_USort_RCs_Beam_2rfi.shtml)	06-January-2020
Data conversion:	Software revision	Document revision
   1.	Convert unformatted .RAD file (radial components) to readable text	[List_Radial](http://192.168.1.74/~wera/List_Radial.shtml)	[V 1.2.0](http://192.168.1.74/~wera/history_List_Radial.shtml)	06-January-2020
   2.	Convert unformatted .RAD file (radial components) to readable text	[List_Radial_dB](http://192.168.1.74/~wera/List_Radial_dB.shtml)	[V 1.2.0](http://192.168.1.74/~wera/history_List_Radial_dB.shtml)	06-January-2020
   3.	Convert unformatted .RAD file (radial components) to NOAA .ruv format	[List_Radial_NOAA](http://192.168.1.74/~wera/List_Radial_NOAA.shtml)	[V 2.3.0](http://192.168.1.74/~wera/history_List_Radial_NOAA.shtml)	06-January-2020
   4.	Convert unformatted GDOP file to readable text	[List_GDOP](http://192.168.1.74/~wera/List_GDOP.shtml)	[V 1.1.0](http://192.168.1.74/~wera/history_List_GDOP.shtml)	06-January-2020
   5.	Convert .RAW data to .SORT/.RFI data	[wera16_raw_2sort](http://192.168.1.74/~wera/wera16_raw_2sort.shtml)	[V 1.3.0](http://192.168.1.74/~wera/history_wera16_raw_2sort.shtml)	06-January-2020
   6.	Convert .USORT/.URFI data to .SORT/.RFI data	[usort_to_sort](http://192.168.1.74/~wera/usort_to_sort.shtml)	[V 1.1.0](http://192.168.1.74/~wera/history_usort_to_sort.shtml)	06-January-2020
Support programs:	Software revision	Document revision
   1.	Convert unformatted .RAD file (radial components) to ASCII version	[Radial2ASCII](http://192.168.1.74/~wera/Radial2ASCII.shtml)	[V 1.1.0](http://192.168.1.74/~wera/history_Radial2ASCII.shtml)	06-January-2020
   2.	Convert ASCII .RAD file (radial components) to unformatted version	[ASCII2Radial](http://192.168.1.74/~wera/ASCII2Radial.shtml)	[V 1.1.0](http://192.168.1.74/~wera/history_ASCII2Radial.shtml)	06-January-2020
   3.	Convert unformatted .SPEC file (Spectra on Grid) to ASCII version	[SPEC2ASCII](http://192.168.1.74/~wera/SPEC2ASCII.shtml)	[V 1.1.0](http://192.168.1.74/~wera/history_SPEC2ASCII.shtml)	06-January-2020
   4.	Show the header of a WERA file	[Show_Header](http://192.168.1.74/~wera/Show_Header.shtml)	[V 1.1.0](http://192.168.1.74/~wera/history_Show_Header.shtml)	06-January-2020
Comments to Klaus-Werner Gurgel: [kw@wera-radar.de](mailto:kw@wera-radar.de)   |   [Impressum](http://192.168.1.74/~wera/impressum.shtml)