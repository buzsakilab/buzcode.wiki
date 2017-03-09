Functions in this toolbox should be named bzFunctionName()

ANALYSIS FUNCTION TYPES:  
Detectors (i.e. bzDetectRipples)  
Workspace functions (i.e. bzWaveSpec)  
...



Detectors should input basepath, and output/save detected events in .events.mat format.  
How to include input parms? Second input?



# FORMATTING STANDARDS:

DEFAULT FILE HEADER (Documentation)

% USAGE

% INPUTS


% OUTPUTS

% HELP


% SWITCHING BEHAVIOR (input args vs folder paths)


# Protocol on modifying toolbox functions
Option 1: Maintain FMA toolbox compatibility - never break backwards compatibility on an FMA function. If modifying FMA function in a way that breaks backwards compatibility, rename the function. ex. FindRipples_bz.

Option 2: Keep FMA in the repository and change functions one by one, as you use the toolbox, every time you use an FMA function that has not been modified to take buzcode formatting, update it to take buzcode formatting. This option involves breaking compatibility for input format. A good way to manage this might be to remove FMA completely, add functions back (buzcode compatible) as used/needed/updated.  

Option 3: An option that modifies FMA functions to take either buzcode or FMA input, and thus doesn't break backwards compatibility. Possibility: write a set of InputManagement functions that we can put in the beginning of FMA functions that detect the input type and convert it to whatever that function needs to run.