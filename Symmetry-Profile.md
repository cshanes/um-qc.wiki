# Summary and information about symmetry profile

# Introduction

When generating a profile, two profiles will be created.  One is the original profile, and the other is the symmetry profile.  The symmetry profile gives the user a better look at the symmetry of the ROI.  Small groups of ineffective elements might be detected on this profile that are obscured by slow variations in brightness over the array or near the edges of the array.  Note that a dip that is symmetric about the center of the array might not be detected in this profile. 

It's important to note that the symmetry profile depends on the user selecting the full and exact width of the ROI.  Details for how the symmetry profile is calculated are described below.


# Details

The symmetry profile is calculated as follows:

  1. Given an existing Profile, a new symmetry profile is created and the midpoint of the original profile is found.
  1. Given the midpoint of the original profile, C, each value of the new symmetry profile is assigned as follows:
  {{{
        for(int i = 0; i < originalProfile.length/2; i++) {
            symmetryProfile[= ABS(originalProfile[C + i](i]) - originalProfile[- i](C)) * -1;
        }
  }}}

Note that the above code block is missing some details for simplicity sake.  There is some special handling for odd/even length profiles and finding the midpoint.

Additionally, the symmetry profile values are calculated so they are always negative.  That way the differences appear as "dips" (rather than possibly being peaks).  In the above code, I take the absolute value of the difference and multiply it by -1 to enforce it as a "dip".