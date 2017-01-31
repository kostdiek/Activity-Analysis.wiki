Welcome to the Activity-Analysis wiki!

The code found here is mostly Mathematica code (typically .nb files), with a rewrite in Python (.py files). The code is meant to analyze data taken during radioactivity measurements using germanium detectors, both coaxial and planar detectors. The code is meant to do the following:
- Open and load the data file(s)
- Remove the header information and save it separately.
- Extract from the header, information such as the length of the measurement in seconds. 
- Add together appropriate data files. For example, some measurements, taken over the course of days, were in fact broken up into single hour long measurements. Adding these measurements back together is necessary for statistics. 
- Find the gamma ray peak of interest, which can vary depending on the radioactive sample being measured.
- Calculate the average count rate on either side of the peak of interest (high- and low- energy side of the peak).
- Calculate the total number of counts in the peak. 
- "Draw" a line from the high-energy average to the low-energy average on either side of the peak. 
- Subtract the "background" (calculated in the last step) from the total number of counts in the peak. 
- Export average, totals, time of measurement in seconds, etc. for later use.

This code was meant to standardize and speed up the process of analysis and has been bases on peer-reviewed papers and textbooks describing gamma-ray spectroscopy. 

Examples of graphs based on this code are as follows:
Counts of gamma rays recorded by the detector versus the energy for those counts:
![1 Day Measurement with Detector](https://github.com/kostdiek/Activity-Analysis/blob/master/1DayAwayBold.png)
The upper line, in red, is the measurement of a radioactive sample. The lower line, in blue, is a blank measurement (no sample). 
The detector efficiencies measured with a calibration source for a total of 10 times:
![Detector Efficiencies](https://github.com/kostdiek/Activity-Analysis/blob/master/DetectorEff_large.jpg)
The detector efficiencies are calculated as the total number of decays recorded by the detector divided by the number of decays that should be emitted from the source. Two detectors were measured together for a total of 10 times. Detector 1 is shown as black squares and Detector 2 is shown as red circles. The final measurement, or set, is drastically lower because of a change in detector positions. 
Corrected Activity for the radioactive sample:
![Sample Activity](https://github.com/kostdiek/Activity-Analysis/blob/master/Activity_large.jpg)
The activity of the sample was measured with two detectors and the final corrected activity for each detector and for each of the 10 measurements is shown here. Detector 1 is shown in black squares and Detector 2 is shown in red circles. For the final measurement, the total number of corrected decays for each measurement and each detector were added together and divided by the total time. The final activity plus its error is illustrated by the gray band. 