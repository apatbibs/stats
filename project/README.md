[Information on editing a Markdown document](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

# Data

## Source

(1-2 paragraphs) Describe where the data came. If data are on-line, provide links.

The data of which I am analyzing for my final project is 62 processed electron precipitation .nc arrays from the Medium Energy Proton/Electron Detectors (MEPED) aboard the EUMETSAT MetOp Satellite. The time range of the data is over the course of the month of January 2014, and the electron precipitation data is gathered from the two angled detectors on the satellite. The base data was procured from the POES database on the NOAA Website at https://www.ncei.noaa.gov/data/poes-metop-space-environment-monitor/access/l1a/v01r00/2023/noaa15/, after which it was run through a python script to filter proton contamination and subsampled to a 16-second cadence. After 2012, the cadence for data collection was switched from a 16-second averaged count rate to 2-second averaged count rate. By subsampling, we can accurately analyze and compare each data set at the smallest interval that they both can run at. MetOp-02, the instrument I will be using, is one of 8 instruments utilized by MAPLE, the electron precipitation research project I am currently working at as a research assistant. It is being analyzed with data acquired from the Disturbance Storm Time (DST) index, which measures geomagnetic storm intensity in the unit of nanoTeslas (nT), to see if there is a plausible correlation between storm intensity and electron precipitation.





## Interpretation

(1-2 paragraphs) Describe what is measured at a basic level. Provide links to 1-2 high-level descriptions (web pages or papers). This should be a text version of your two-minute overview.

The MEPED instrument aboard the MetOp satellite contains 2 proton telescopes and 2 electron telescopes, each with 90-degree and 0-degree detectors. It has 6 proton channels and 3 electron channels (~ 25 keV to 2500 MeV), with the 6th proton channel being used to count relativistic electrons from instrument contamination. Each file represents one day of data collection, and by taking the mean of the electron counts in each channel for each file, we get an average for the entire day. From there, I can calculate the standard deviation of the data and find an appropriate conference interval and CI band for it. 





https://repository.library.noaa.gov/view/noaa/15751/noaa_15751_DS1.pdf

# Exploratory Data Analysis

Provide 1-3 plots that characterize general features of the data. These plots will be revised as you project progresses. The first version should be of what you presented the first time.

![0 Degree Detector Electron Precipitation Means Over Time](project_IIIa.png)
This plot depicts the processed data from the NOAA-19 (n19) instrument aboard the POES Satellite. After realizing that I did not have enough data from the n19 instrument to perform a meaningful statistical analysis, I decided to pivot to the MetOp-02

![Electron Precipitation Means with Mean Geomagnetic Storm Intensity Plotted from Jan 1 to Jan 31 2014](project_IIII/project_IIIIa.png)

This plot depicts the 0 degree and 90 degree mean electron precipitation counts over time in the form of days in January 2014. Under both of these plots is the corresponding mean DST values for each day. For the data covered by the DST intex, major geomagnetic storms often correlate to a drop in nT below -50. Since no value of that magnitude was recorded in January 2014, any correlation found in later plots will unfortunately be somewhat weak.

# Statistical Test

## Description



Explain what you want to quantify with statistical methods. Provide references to any equations used.

You can use plain text for equations, e.g., y=mx+b, or LaTeX, e.g., $y=mx+b$.

For my statistical analysis, I have set out to calculate the respective r-values, P-values, Confidence Intervals, and CI Bands for two specific cases: detecting correlation between neighboring electron channels of the 0 degree and 90 degree electron detectors and detecting correlation between mean electron precipitation and the mean deviation of horizontal magnetic field strength as depicted in the Disturbance Storm-Time index. For my r-value, I am using a Pearson correlation coefficient, the equation of which is $\frac{\sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum_{i=1}^{n} (x_i - \bar{x})^2 \sum_{i=1}^{n} (y_i - \bar{y})^2}}$, to determine how well the data fits the best fit line. It has a scale of 0 to |r| = 1, where the closer to 1 it is the stronger the relation between the data is.
From Devore, The P-value is stated to be the probability of obtaining a value of the test statistic at least as contradictory to H0 as the value calculated from the available sample, assuming that the null hypothesis is true. (p. 329) The null hypothesis is what we are trying to refute. 
The P-value and Confidence Interval are intrinsically related by alpha. Alpha is calculated by dividing the CI percentage by 100 and subtracting the decimal from 1. If the p value is less than or equal to that alpha, the null hypothesis can be rejected, and a correlation is probable. 

## Results


![Channel Mean Correlations](project_IIII/project_IIIIb.png)

In the top left plot, a moderately positive r value of 0.547 is calculated using the SciPy pearsonr script. The bounds for a 95% CI of this r value was calculated to be [0.239, 0.755]. With a P-value of 0.00146 falling well under alpha = 0.05, a probable correlation can be found.

In the top right plot, an r value of 0.647 is calculated using the SciPy pearsonr script. The bounds for a 95% CI of this r value was calculated to be [0.379, 0.814]. With a P-value of 8.44*10⁻⁵ falling well under alpha = 0.05, a correlation between channels 3 and 4 of the 0-degree detector is probable.

In the bottom left plot, an r value of 0.731 is calculated, and the bounds for a 95% CI of this value was calculated to be [0.509, 0.862]. With a P-value of 2.96*10⁻6 falling well under alpha = 0.05, a correlation between channels 1 and 2 of the 90-degree detector is probable.

In the bottom right plot, an r value of 0.748 is calculated, and the bounds for a 95% CI of this value was calculated to be [0.535, 0.871]. With a P-value of 1.33*10⁻⁶ falling well under alpha = 0.05, a correlation between channels 3 and 4 of the 90-degree detector is probable.

Since each P-value in this dataset is well under the alpha threshold, it is very probable that there is a relationship between the two channels compared against each other. An inference can be made that due to the closeness in location of the instruments, they will often be receiving similar results. 


![0 Degree Channel Mean VS DST Mean Correlation](project_IIII/project_IIIIc.png)


![90 Degree Channel Mean VS DST Mean Correlation](project_IIII/project_IIIId.png)

Of the plots above, only channel 1 on the 0-degree detector shows any statistically significant correlation. With r-values ranging from -0.087 to -0.288, these r-values are not strong enough to make a meaningful conclusion about the correlation between the geomagnetic activity captured in the observed month’s DST index. The P-values also fall above alpha = 0.05, meaning that they cannot disprove the null hypothesis. While the negative slopes do indicate that stronger geomagnetic activity in the -nT range can lead to higher electron precipitation, the data is not strong enough to confirm that hypothesis. Perhaps if another month was used where strong geomagnetic activity is known to have occurred the data would be more conclusive.


# References

Add references to any web page or paper that you read as you worked on this project.

Example:

* [Devore, 2012](Devore, J. L. (2012). Probability and statistics for engineering and the sciences (8th ed.). Brooks/Cole, Cengage Learning.)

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
