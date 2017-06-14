Functions in this toolbox should be named bzFunctionName(), the bz* indicates it is a function that is compatible with our [Formatting Standards](https://github.com/buzsakilab/buzcode/wiki/Code-Standards-and-Protocols#formatting-standards).  When adding a function to the repository, please also add its name and a brief description to the respective Contents.txt file within that directory

ANALYSIS FUNCTION TYPES:  
Detectors (i.e. bzDetectRipples)  
Workspace functions (i.e. bzWaveSpec)  
...

NOTE: Basepath is the default input for buzcode functions


Detectors should input basepath, and output/save detected events in .events.mat format.  
How to include input parms? Second input?



# FORMATTING STANDARDS:

**All** functions should be able to take variables from the workspace as inputs. Additionally, a switch/case can be used to pass a folder path (basepath) as the first argument and variables can be loaded from that folder.  An example: 

`if isstr(varargin{1})  % if first arg is basepath
___addRequired(p,'basepath',@isstr)
   addRequired(p,'channel',@isnumeric)
    parse(p,varargin{:})
    xmlfile = dir([p.Results.basepath '/*xml']);
    params = bzLoadParameters([p.Results.basepath '/' xmlfile.name]);
    lfp = bzLoadFLP(p.Results.channel);
elseif isnumeric(varargin{1}) % if first arg is filtered LFP
    lfp = varargin{1};
end`

DEFAULT FILE HEADER (Documentation)

% USAGE

% INPUTS


% OUTPUTS

% HELP


% SWITCHING BEHAVIOR (input args vs folder paths)

# Default input/output arguments:
### INPUTS
* 'basename' -base file name to load
* 'basepath' -path to recording (where .dat/.clu/etc files are)
* 'saveMat' - true/false that determines whether the function will save data/output into .mat files or just return outputs
* 'overwrite' - true/false that determines whether the function will save over pre-existing .mat files from previous function calls
* 'saveLocation' - path to where you would like output files saved
* 'rejectChannels' - vector of 'bad' channels that you DO NOT want the function to use
* 'channels' - vector of channels that you DO want the function to use/return

### OUTPUTS
