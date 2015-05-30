# Curvilinear Profile plugin summary and documentation

# Introduction

The Curvlinear Profile plugin takes a curvilinear median image and produces a profile of the user-selected ROI.

# How-to

To use the Curvlinear Profile plugin, the user must first have a median image open in ImageJ.

  1. Select median image window
  1. Go to menu: Plugins -> Curvilinear Profile
  1. A new window will come up that looks like this: ![](http://um-qc.googlecode.com/files/CurvilinearPlugin1.png)
  1. First push the "Set Circle" button.  You will get a prompt that will instruct you to select three points along the top of the arc.  Select three points like so: ![](http://um-qc.googlecode.com/files/CurvilinearPlugin2.png)
    - *Note that the circle calculation is more accurate if the points you select are more spread out along the arc
  1. When you select the third point, it will draw the circle that is calculated from the three points: (See below for equations and calculations used to find the circle) ![](http://um-qc.googlecode.com/files/CurvilinearPlugin3.png)
  1. Next, push the "Set Corners" button.  You will get a prompt that will instruct you to select the top left and top right corners of the ROI.  Select the left and right corners and it will draw the lines that should outline the ROI: ![](http://um-qc.googlecode.com/files/CurvilinearPlugin4.png)
  1. Next, push the "Set Radii" button.  You will get a prompt that will instruct you to select two radii of the region of interest.  Select two points and it will outline the whole ROI: ![](http://um-qc.googlecode.com/files/CurvilinearPlugin5.png)
  1. Once each parameter is set, push the "Get Profile" button to see the profile and the symmetry profile of the ROI.  For information on the profile window, see this page: http://code.google.com/p/um-qc/wiki/ProfileResultDocumentation.  For more information on symmetry profiles see this page: https://code.google.com/p/um-qc/wiki/SymmetryProfile

# Design

  - Curvilinear profile is produced by taking the mean pixel value of each "column" of the selection.
  - The buttons on the left side of the window get enabled as previous ones are set.  For example, you cannot set a width until the circle is set, and you can't set the radii until the width and circle are set.
  - The "circle" is calculated with the user's three selected points.  Information on equations used for that calculation can be seen here: http://paulbourke.net/geometry/circlefrom3/