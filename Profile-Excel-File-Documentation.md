# Documentation for Profiles exported to Excel

# Introduction

This wiki documents the excel files that are created when exporting a profile.

# Details

When you export a profile to Excel and open it, it will look like this:

![](http://um-qc.googlecode.com/files/ExcelScreenshot3.png)

In the very first column on the left side are the values of each column of the profile.  To the right of that is the filename of the median image that the profile was produced from.  Below the filename are some statistics of the profile (MAD, Median, and MAD / Median).

Below the statistics are the Dynamic Range, Number of Elements, Horizontal Scale, and Dip Threshold(dB below median) cells.  If the user enabled the Dynamic Range and Number of Elements fields in the Profile window before exporting the profile to Excel, those values will be in the cells.  If the values were not specified by the user, the cells will be left empty and the user can input their values.  Horizontal scale is calculated as: (number pixels in original image / number of elements).

It's important to note that some columns will only show up if the user enables and enters in the Dynamic Range the Number of Elements.  For example, **Dip Area (dB - % of Profile)** and **Dip Area (dB - % of Profile from dB threshold)** will be shown if Dynamic Range is specified.  Additional columns will be present if both Dynamic Range and Number of Elements are specified by the user before exporting the profile to Excel.

Additionally, there are columns that appear regardless of Dynamic Range and Number of Elements being present, but they still rely on the numbers in those cells.  For example, the "Area in elements/median" column will be present every time the user profile (even if they don't enter the Number of Elements before exporting the profile) but the value will read "0.00" and Excel will have warn the user know that the formula in the cell refers to a cell that is empty (the green corner in these cells):

![](http://um-qc.googlecode.com/files/ExcelFormulaWarning.png)

Here's a list of columns that use formulas that reference another cell in the spreadsheet and which cell they reference:

  - **Area in elements/median**: # Elements cell
  - **Dip depth (dB)**: Dynamic Range cell
  - **Dip area (dB elements)**: # Elements cell, Dynamic Range cell
  - **Dip Area (dB - % of Profile)**: Dynamic  Range cell
  - **Dip Width (elements) threshold -4 dB from median**: # Elements cell
  - **Dip Width (elements) threshold -6 dB from median**: # Elements cell

Below the statistics are more detailed statistics on the dips that were selected by the user on the Profile results window (by selecting the Peak Definition Threshold (MADs)).  Description of each column/calculation:

  - **Min**:  The minimum value of the dip
  - **Signal at half max**: Is calculated as: {{{ median - (median - dip.getMin()) / 2 }}}
  - **Area at FWHM**: FWHM is short for Full Width Half Max.  This is the area in pixel values integrated over the scan lines in the valley under FWHM
  - **Area/median**: The area in integrated pixel values in the valley under FWHM divided by median pixel value for the profile
  - **Area in elements/median**: Is calculated as:{{{ (area under FWHM / median) * numElements / (# columns in profile) }}} I.e., **area in pixel values integrated over the number of elements within the FWHM**
  - **Dip depth (dB)**: Is calculated as: {{{ dynamic range * (median - dip.getMin())/256 }}}
  - **Dip width percentage**: Is calculated as:{{{ dip.width / profile.width }}}
  - For an explanation of the rest of the columns, please see below

![](http://um-qc.googlecode.com/files/excelEquations3.png)
![](http://um-qc.googlecode.com/files/ExcelEquations1.png)
![](http://um-qc.googlecode.com/files/ExcelEquations2.png)