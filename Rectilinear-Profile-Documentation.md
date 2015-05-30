# Documentation for Rectilinear Profile plugin

# Introduction

The Rectilinear Profile plugin takes in a median image of a rectilinear ultrasound image and produces a profile of the user selected ROI


# How-to

The user must first have a median image open in ImageJ

  1. Select the median image window
  1. Go to menu:  Plugins -> Rectilinear Profile
  1. A new window will come up that looks like this: ![](http://um-qc.googlecode.com/files/RectPluginWindow1.png)
  1. The user can drag or resize the yellow selection box.
    - User can also use the controls on the left panel of the window to finely adjust the dimensions of the selected region
  1. When the user is happy with the selection, click the "Get Profile" button to produce a profile of the selected region
  1. After pushing the "Get Profile" button, a two new profile windows will pop-up (the regular profile and the symmetry profile), that looks like this: ![](http://um-qc.googlecode.com/files/ProfileWindow3.png)
  1. For more details on the Profile Window, go to this wiki page: http://code.google.com/p/um-qc/wiki/ProfileResultDocumentation. For more information on symmetry profiles see this page: https://code.google.com/p/um-qc/wiki/SymmetryProfile

# Design

A rectilinear profile is produced by taking the mean pixel value of each column in the selected region.  