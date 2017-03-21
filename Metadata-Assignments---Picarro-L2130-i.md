At each level of data processing, a metadata header is written to each output file. This page documents the metadata variables that are expected/written at each level of data processing.

#### L0
**1. Site ID, location, contact information variables**
* latitude, longitude, elevation of site
* PI Name and email address
* Who collected the data? / Who to contact with questions about the data (if not PI)?
* Analyzer brand, model number, serial number
* Height of collection inlet above surface?

**2. List of variables contained in the data file**
* what does each column of data represent?
* what are the units of the data?
* _Default variables:_
   * Time: YYYY, MM, DD, hh, mm, ss, EPOCH_TIME
   * Instrument performance: ALARM_STATUS, INST_STATUS, CavityPressure, CavityTemp, WarmBoxTemp,DasTemp,EtalonTemp
   * Valve status (relevant in some setups, not in others): MPVPosition, OutletValve, ValveMask
   * Humidity and Isotope Measurements: H2O, Delta_18_16, Delta_D_H
   * Other spectral info: CH4, n2_flag, baseline_shift, slope_shift, residuals

**3. Details about how the script was run:**
* Time stamp for when the data was processed (specifically, the moment that line in attach.L0.header is called)
* What values were specified for averaging.length.in.minutes and minimum.number.of.datapoints in the L0_user_specs.R file? Respectively, these choose for the ambient data: (a) the time resolution of the output L0 ambient data and (b) how many measurement points within each unit of "time resolution" were required to average, report data? For example, default values are 1 and 20, which means at least 20 measurements must be present in a 1 minute block to report that average.
* Time resolution for calibration data also reported, but this script does not change it! It's hard coded to be 1/70 minutes/observation.

#### L1
Is there actually anything new that needs to be added here?

#### L2
**1. What design choices were made to generate the calibration data?**
* How many degrees of freedom were there in the "flexible" spline that found breaks in calibration data?
* How many degrees of freedom were there in the "stiff" splines that were used to determine "stable" calibration points?
* What thresholds were used to determine what absolute value of spline derivatives were deemed not stable enough?
* What criteria were placed on what mean standard values were "permitted?"

#### L3