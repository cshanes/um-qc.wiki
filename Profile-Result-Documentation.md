# Documentation for profile panel with graph

# Introduction

This is documentation for the Profile Window

![](http://um-qc.googlecode.com/files/ProfileWindow4.png)

# Details

  1. The user can use the Peak Definition Threshold (MADs) selector to pick which dips will be analyzed in the exported Excel spreadsheet.
    - The dips that will be exported are highlighted in blue
    - For more info on the excel spreadsheet and dip info, go here: http://code.google.com/p/um-qc/wiki/ProfileExcelFileDocumentation
    - MAD is short for Median Absolute Deviation.  For more information on MAD, go here: http://en.wikipedia.org/wiki/Median_absolute_deviation
  1. The user can input the Dynamic Range and Number of Elements if they have that information.  If the user has the information and wants it included in the Profile Excel report, they need to click the check boxes to enable those fields.
    - If both Dynamic Range and Number of Elements are enabled, all of the dip calculations will be shown in the resulting Excel file (dip width in elements, dip area with adjusted threshold, etc.)
    - If either one or both are missing, then the dip calculations with adjusted threshold values will not be shown.  The reason for this is because these calculations are done in the Java code at the time of the Excel file creation so the values have to be there.
  1. When the user is ready to export, click the "Export Profile to Excel" button.  This will pop up a save dialog that looks like this:  ![](http://um-qc.googlecode.com/files/SaveDialog1.png)
  1. The user can select the filename and file location for the excel spreadsheet to be saved to.  Click OK when done, and the spreadsheet will be created

# Low Pass Filter

The purpose of the Low Pass Filter is to make a single peak out of peaks that are split into two.  To use the Low Pass Filter:
  1. Select a range on the graph that you want to use the Low Pass Filter on: ![](http://um-qc.googlecode.com/files/LowPassFilter1.png)
  1. After selecting a range on the graph, the Low Pass Filter button will now be enabled.  Use the control to select the "Radius" of the Filter, and then click the Low Pass Filter button.
  1. After the filter runs, the previously selected range will be filtered, the selected region will no longer be there, the Low Pass Filter button will be disabled and the Reset button will be enabled: ![](http://um-qc.googlecode.com/files/LowPassFilter2.png)
  1. The user can undo, or reset the low pass filter and return it to its original state by clicking the Reset button beneath the Radius selection.
    - One downside of this new functionality is that the user is no longer allowed to click and drag to zoom in on an area on the chart.  While not as convenient, the user is still allowed to use the Right Click menu to zoom

# Crop Profile

The purpose of the Crop feature is to allow the user to "crop" out any non-relevant values that are in the profile.  For example, when using the Curvilnear Profile plugin, it can be difficult to select the exact edges of the ROI resulting in a profile with huge dips at either end, like this: ![](https://um-qc.googlecode.com/files/profileBadEdges.png)

**It's important to note that after cropping the profile, all calculations (mean, median, MAD) are redone excluding the cropped profile values.**

The user can then crop the profile to exclude the edges.

To use the crop feature:
  1. Select a range on the graph (the same way as the Low Pass Filter)
  1. After selecting a range, the Crop button will be enabled.  Select the Crop button to crop the profile
  1. After the crop runs, the chart will re-adjust to not show the cropped regions.  For example, after cropping the above profile, the profile will now look like this: ![](https://um-qc.googlecode.com/files/croppedProfile.png)
  1. After performing a crop, the user can undo or reset to the original profile by selecting the Reset button

After performing a crop and exporting the profile, the Excel spreadsheet will grey out any cropped values.  Additionally, both the uncropped and cropped charts will appear in the spreadsheet.  

In the screenshot below, you can see that the greyed out values on the left side of the spreadsheet are the "cropped" values: ![](https://um-qc.googlecode.com/files/croppedNumbersExcel.png)

In this screenshot you can see the original cropped profile with the additional uncropped profile graph in the same spreadsheet: ![](https://um-qc.googlecode.com/files/croppedAndUncroppedProfiles.png)