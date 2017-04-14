We use .mat-based metadata and we will ask that this metadata be put in by the user before other functions are able to act on the data in a fully-compatible manner.

Data is assumed to be organized into session folders.  Typically a session is a recording during one working day, say for 2-11 hours.  Each session folder has a name /basename/ and files in it will have names such as basename.dat, basename.xml, basename.SessionMetadata.mat.  The session folder's full path is called basepath.  Basepath is the default input for buzcode functions and again, is assumed to always end with a directory called basename.

We have two levels of initial Metadata organization we have decided to start with - Animal and Session.  

Animalname.AnimalMetadata.mat can be created at any time including before any recordings are made and it includes things like surgical notes, probes implanted, viruses used, etc.  A Animalname.AnimalMetadata.mat file is created in this process and saved somewhere, commonly this might be in a directory containing all data for that animal (in which might also be found data for each recording session, typically a session is a recording during one working day).

Basename.SessionMetadata.mat can be created only after a recording is made and it includes things like turns on each drive since surgery, badchannels, badshanks, behavioral information, .dat file names sizes and durations, etc.  A Basename.SessionMetadata.mat file is created in this process and saved somewhere, commonly this might be in a directory containing all data for that animal (in which might also be found data for each recording session,).

This plat



Typical organizations:
Intan:
...etc/BasepathWhereLastDirectoryIsBasename/ timestamped_folderfordat1/ amplifier.dat
...etc/BasepathWhereLastDirectoryIsBasename/ timestamped_folderfordat2/ amplifier.dat
...

Amplipex
...etc/BasepathWhereLastDirectoryIsBasename/ basename01.dat
...etc/BasepathWhereLastDirectoryIsBasename/ basename02.dat
...

