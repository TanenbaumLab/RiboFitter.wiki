## How to use RiboFitter. 
### Introduction
Ribofitter was developed to determine the number of ribosomes translating an mRNA and the exact time at which individual ribosomes initiate translation. The model reconstituted a raw intensity trace by positioning one or more single ribosome translation events along the trace, using the theoretical intensity profile of a single translating ribosome [1]. The sum intensity for each time point of all theoretical single ribosome intensity traces is calculated and compared to the raw intensity trace. By optimizing the number and the position of ribosomes in an iterative fashion the model generates the optimal fit to the data. See for a detailed description of the fitting approach Boersma and Khuperkar et al.[1]. We here describe how to use the Ribofitter Script, written in the R-coding language. 

### Instructions
Ribofitter requires the following information to perform fitting of the translation initiation events: 
-	Raw (bleach corrected) intensity traces quantified by a spot tracking tool, like TransTrack[1].
-	The acquisition interval. 
-	The experimentally determined build-up time, i.e. the time it takes to translate the epitope array used to visualize translating ribosomes that translate in frame one. 
-	The elongation time, i.e. the time it takes to translate the remaining part of the coding sequence of the reporter.
-	The single ribosome intensity of a ribosome translating in frame one. 
-	The experimentally determined build-up and elongation time and the single ribosome intensity of a  translating ribosome that is translating in the second translation frame (not required when using the script for just one translation frame). 

The following steps need to be performed in order to run the Ribofitter script: 
1.	Create a .csv file (make sure that the file is saved as a comma delimited .csv file!) of the measured intensity traces for both the SunTag and the MoonTag data, as given below. Each column should contain one intensity trace. The first column is used to indicate the frame. The translation initiation times of one translation frame can also be determined, in that case only one .csv file is required (see below). 
2.	Before running the script make sure that the build-up and elongation times as well as the single ribosome intensities and the acquisition interval (in seconds!) are set correctly, at, respectively, lines 5 to 9 in the script for the first translation frame and lines 15 to 17 in the script for the second translation frame. In lines 23 to 28 the computational fitting parameters can be adjusted. Please note that these fitting parameters were determined experimentally, and that it is not recommended to change these values! 
3.	When the correct parameters are set, the entire script can be selected and executed. 
4.	Dialog boxes will appear, allowing you to select the .csv-file containing the intensity traces for the first translation frame, followed by the file containing the intensity traces second translation frame. When interested in only one translation frame, press “CANCEL” once the second dialog box has appeared. 
5.	Ribofitter will now start to determine the most probable translation initiation site. During the calculations, the process is monitored and will be displayed in the Console window of the R interface as:  

_[1] "mRNA 1; iteration 0/1000"_

_[1] "mRNA 1; iteration 100/1000"_

_[1] "mRNA 1; iteration 200/1000"_

_[1] "mRNA 1; iteration 300/1000"_


6.	When the script has finished the following message will appear in the Console window of the R interface:

_[1] "Finished"_

7. A dialog box will now appear allowing you to select a folder to save the files. 

### Output
The script will provide the following files: 
-	A Plots.pdf file containing plots displaying the intensity traces, fits to these traces and the time points at which ribosomes initiated translation along these traces. Ribosomes initiating translation in the first translation frame are represented by green triangles, the ribosomes initiating translation in the second translation frame by triangles in blue. The number of initiating ribosomes as well as the RMSE is displayed on the right side of the plot, where green and blue numbers represent values determined for the first and second translation frame, respectively. 
-	An All_results.csv file containing the following information based on the best fit: 

Column 1: mRNA ID

Column 2: Number of ribosomes translating in the first frame

Column 3: Initiation times of ribosomes translating in the first frame (in seconds)

Column 4: The error of the fit to the data corresponding to the first translation frame
 
Column 5: Number of ribosomes translating in the second frame

Column 6: Initiation times of ribosomes initiating translation in the second frame (in seconds)

Column 7: The error of the fit to the data corresponding to the second translation frame

Column 8: The time corresponding to the intensity trace 

Column 9: The number of ribosomes translating the first frame at a given frame*

Column 10: The number of ribosomes translating the second frame at a given frame*

Column 11: The time difference between two consecutive initiation events in the data corresponding to the first translation frame (in seconds)

Column 12: The time difference between two consecutive initiation events in the data corresponding to the second frame (in seconds)

*Note that the identified initiation times are rounded off to the nearest frame. 

### References
[1] Multi-color single-molecule imaging uncovers extensive heterogeneity in mRNA decoding 
Boersma and Deepak Khuperkar et al, Cell, 2019 

