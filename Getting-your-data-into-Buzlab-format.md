We use .mat-based metadata and we will ask that this metadata be put in by the user before other functions are able to act on the data in a fully-compatible manner.

We have two levels of organization we have decided to start with - Animal and Session.  

basename_AnimalMetadata.mat can be created at any time including before any recordings are made and it includes things like surgical notes, probes implanted, viruses used, etc.  A .mat file is created in this process and saved somewhere, commonly this might be in a directory containing all data for 

Typical organizations:
Intan:
...etc/BasepathWhereLastDirectoryIsBasename/ timestamped_folderfordat1/ amplifier.dat
...etc/BasepathWhereLastDirectoryIsBasename/ timestamped_folderfordat2/ amplifier.dat
...

Amplipex
