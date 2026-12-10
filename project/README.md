
# Data

## Source

   I am analyzing 62 processed electron precipitation .nc arrays from the Medium Energy Proton/Electron Detectors (MEPED) aboard the EUMETSAT MetOp Satellite along with geomagnetic storm intensity data from the Disturbance Storm Time (DST) index for my final project. Both data sets have a time rage from January 1st to January 31st, 2014. The electron precipitation data is gathered from the two angled detectors aboard the MetOp satellite. The base data was procured from the POES database on the NOAA Website at https://www.ncei.noaa.gov/data/poes-metop-space-environment-monitor/access/l1a/v01r00/2023/noaa15/, after which it was run through a python script to filter proton contamination and subsampled to a 16-second cadence. After 2012, the cadence for data collection was switched from a 16-second averaged count rate to 2-second averaged count rate. By subsampling, we can accurately analyze and compare each data set at the smallest interval that they both can run at. MetOp-02, the instrument I will be using, is one of 8 instruments utilized by MAPLE, the electron precipitation research project I am currently working at as a research assistant. The DST data was provided by Dr. Weigel via the NOAA Database https://www.ncei.noaa.gov/products/geomagnetic-indices, and is measured in nanoTeslas (nT). I am using  to see if there is a plausible correlation between storm intensity and electron precipitation. 

## Interpretation

  The MEPED instrument aboard the MetOp satellite contains 2 proton telescopes and 2 electron telescopes, each with 90-degree and 0-degree detectors. It has 6 proton channels and 3 electron channels (~ 25 keV to 2500 MeV), with the 6th proton channel being used to count relativistic electrons from instrument contamination. Each file represents one day of data collection, and by taking the mean of the electron counts in each channel for each file, we get an average for the entire day. The other data set I am using for my statistical analysis, as mentioned above, is the DST index measured in nanoteslas. Like the data from the MetOp Satellite, I calculated the mean storm intensity values per day to use in my statistical analysis. This way, each data set had matching time values. For the DST Index, geomagnetic storm intensity values dropping below roughly -50 nT or -100 nT indicate the occurrence of geomagnetic storms. Once I have the daily means of the MetOp and DST data sets, I am able to calculate appropriate correlation coefficients between them and the related P-values, confidence intervals and CI bands. 


# Exploratory Data Analysis


![0 Degree Detector Electron Precipitation Means Over Time](project_IIIa.png)

  This plot depicts the processed data from the NOAA-19 (n19) instrument aboard the POES Satellite. After realizing that I did not have enough data from the n19 instrument to perform a meaningful statistical analysis, I decided to pivot to the MetOp-02

![Electron Precipitation Means with Mean Geomagnetic Storm Intensity Plotted from Jan 1 to Jan 31 2014](project_IIII/project_IIIIa.png)

  This plot depicts the 0 degree and 90 degree mean electron precipitation counts over time in the form of days in January 2014. Under both of these plots is the corresponding mean DST values for each day. For the data covered by the DST intex, major geomagnetic storms often correlate to a drop in nT below -50. Since no value of that magnitude was recorded in January 2014, any correlation found in later plots will unfortunately be somewhat weak.

# Statistical Test

## Description

  For my statistical analysis, I have set out to calculate the respective r-values, P-values, Confidence Intervals, and CI Bands for two specific cases: detecting correlation between neighboring electron channels of the 0 degree and 90 degree electron detectors and detecting correlation between mean electron precipitation and the mean deviation of horizontal magnetic field strength as depicted in the Disturbance Storm-Time index. For my r-value, I am using a Pearson correlation coefficient to determine how well the data fits the best fit line. The equation used to calculate that value is $\frac{\sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum_{i=1}^{n} (x_i - \bar{x})^2 \sum_{i=1}^{n} (y_i - \bar{y})^2}}$ and it has a scale of 0 to |r| = 1, where the closer to 1 it is the stronger the relation between the data is. From Devore, The P-value is stated to be the probability of obtaining a value of the test statistic at least as contradictory to H0 as the value calculated from the available sample, assuming that the null hypothesis is true (Devore, 2012, p. 329). The null hypothesis is what we are trying to refute. 
  The P-value and Confidence Interval are intrinsically related by alpha. Alpha is calculated by dividing the CI percentage by 100 and subtracting the decimal from 1. If the p value is less than or equal to that alpha, the null hypothesis can be rejected, and a correlation is probable. 
The confidence interval for r in this analysis is calculated via the equation $$
\left[ \tanh\left( \frac{1}{2} \ln\left(\frac{1 + r}{1 - r}\right) - \frac{z_{\alpha/2}}{\sqrt{n - 3}} \right), \, \tanh\left( \frac{1}{2} \ln\left(\frac{1 + r}{1 - r}\right) + \frac{z_{\alpha/2}}{\sqrt{n - 3}} \right) \right]
$$ through Scipy.

## Results

![Channel Mean Correlations](project_IIII/project_IIIIb.png)

  As can be seen from these plots, a positive correlation between the compared electron channels can be observed. In the top left plot, a moderately positive r value of 0.547 is calculated using the SciPy pearsonr script mentioned above. The bounds for a 95% CI of this r value was calculated to be [0.239, 0.755], and since this range does not enclose the null hypothesis, that null hypothesis can be rejected. Additionally, a P-value of 0.00146 falls well under alpha = 0.05. In the top right plot, an r value of 0.647 is calculated with a 95% CI range of [0.379, 0.814]. In the bottom left plot, an r value of 0.731 is calculated with a 95% CI range of [0.509, 0.862]. In the bottom right plot, an r value of 0.748 is calculated with a 95% CI range of [0.535, 0.871]. With P-values of 8.44*10⁻⁵, 2.96*10⁻6, and 1.33*10⁻⁶ falling well under alpha = 0.05, the null hypothesis can be rejected. Since each P-value in this dataset is well under the alpha threshold, it is very probable that there is a relationship between neighboring electron channels. An inference can be made that due to the closeness in location of the instruments, they will often be receiving similar results. 


![0 Degree Channel Mean VS DST Mean Correlation](project_IIII/project_IIIIc.png)


![90 Degree Channel Mean VS DST Mean Correlation](project_IIII/project_IIIId.png)

  Only channel 1 on the 0-degree detector shows any statistically significant correlation with the geomagnetic storm intensities on the Disturbance Storm Time index, with an r-value of -0.612, a 95% CI range of [-0.794, -0.329], and a corresponding P-Value of 2.54*10^-4. Since the null hypothesis of r = 0 does not fall within the CI bounds, the null hypothesis can be rejected for this data set. However, the same cannot be said for the data sets corresponding with channels  2-4 on 0-degree detector and 1-4 on 90-degree detector. Those sets each have r-value confidence intervals that enclose r = 0, and with p values exceeding alpha = 0.05 the null hypothesis cannot be rejected. The negative slopes on the data’s best fit lines do indicate that stronger geomagnetic activity in the -nT range can lead to higher electron precipitation, but as the null hypothesis cannot be rejected in 7 out of 8 cases there is insufficient evidence to fully support that claim.


# References

* [Devore, 2012](Devore, J. L. (2012). Probability and statistics for engineering and the sciences (8th ed.). Brooks/Cole, Cengage Learning.)
* Geomagnetic indices and data. National Centers for Environmental Information (NCEI). (2025a, September 24).   https://www.ncei.noaa.gov/products/geomagnetic-indices
* https://repository.library.noaa.gov/view/noaa/15751/noaa_15751_DS1.pdf

# Grading

Final project presentations, 4:30-7:10 pm in the same room as class. [Final Exam Schedule](https://registrar.gmu.edu/fall-2026-final-exam-schedule/)

Project presentations (10-20 minutes)

Guidelines:
1. Present exploratory data analysis results that are relevant to part 2.
2. Discuss question that you want to answer that requires statistical methods. Discuss related literature, if relevant.
3. Review theory
4. Present results related to question

You may use PPT or present from your README.md file.

Grading:
* All revisions discussed during previous class presentations addressed
* Theory correct
* Results correct
