################################################################################
# Antarctica Project - STATS107
################################################################################


This is the Repository we will use for the Quarter Project for Stats 107, for 
Wesley, Jack, Selina, Dr. Sanchez Gomez, and Nathalie!


################################################################################
**The Most Essential Files Of This Repository Are:**
################################################################################


1. 00_requirements.R file, which was used to install and library the packages 
that were used in the final report. No functions were used in this report. 

2. FinalReport.Rmd, which is the RMD file that is the combined work of all 
authors and includes the code used to make the final paper. 

3. FinalReport.pdf, which is the product of the aforementioned .RMD file, clean 
with no showing R code that will be turned in on Gradescope.

4. FinalReport.aux, which was automatically created when trying to make 
paragraph indents for each section of the final report PDF (needed to Knit).

5. JackD, SS, and WC RMD files: The main work RMD files where the graphs were 
originally created and where some analysis/writing was done before they were 
copied to the final project RMD. The final project RMD is essentially a 
combination of each author's "work" RMD files compiled into one single report 
with writing.

6. These last three files are the cleaned data sets taken from the LTER website 
and were used in every part of the author's RMD and Final Report RMD files:

Monthly_Weather_Clean.csv
SeaIceArea_Clean.csv
SeaIceConc_Clean.csv

Link to the data sources websites can be found in FinalReport.Rmd.


################################################################################
**Extra Files**
################################################################################


1. The images folder contains some of the maps and other images that were used 
in the making of the Final Report PDF.

2. The plots folder only includes a photo of Selina Syed's plot of sea ice 
concentrations over two different regions plotted on the same graph.

3. Project Simple Charts.xlsx is also a collection of preliminary analysis 
graphs that were used to determine what the graphs may look like in R, as a 
test.

4. The .R files, .DS_Store files, and .git files in this repo were made 
automatically during the linking and working process between RStudio and GitHub 
Desktop, while the .git files were also made during the linking process and the 
.gitignore was made to reduce the amount of files that had to be committed on 
GitHub Desktop when a change is made, advised by the TA. Also included are the 
.Rproj folder, also automatically made when linking the RStudio project and 
GitHub.


################################################################################
**How To Use This Repository:**
################################################################################


All graphs, data cleaning to make those graphs, and data analysis was done in 
each author's own .RMD file, and so by clicking on and running the .RMD file of 
a specific author (each one starting with either JackD, SS, or WC), one can see 
how the graphs were made and how they appear in the total report.

IMPORTANT: If at any point the code in an .RMD throws errors, it may be because
of global variables interfering between .RMD files. Please close all other 
.RMDs, then select Session > Restart R, and then reload all chunks (ctrl+alt+r).

To generate Figures 3, 4, and 5 from the Final Report, go to 
WC_DataDescrp_WAP&TempPlots.Rmd and see the comments/code. 

To generate Figure 6 from the Final Report, go to 
SS_SeaIceConcentration_Visualization.Rmd and see the comments/code.

To generate Figures 7, 8, and 9 from the Final Report, go to 
JackD_Temp.Area.Conc.Time_ComparisonVisualisation.Rmd and see the comments/code. 


