// install git 

`sudo apt-get install git-all`

`git config --global user.email "you@example.com"`

`git config --global user.name "Your Name"`

// move to a directory you'd like to have the buzcode repository

`git clone https://github.com/buzsakilab/buzcode`

// make a new branch you'd like to add changes to

`git checkout -b dev master`

// move to the subdirectory you'd like to add to

`cd analysis/spikes/synapticTimescaleConnectivity`

// copy your code/directory here (Don't use lab member names, use a folder name that describes the analysis)

`cd /buzcode`
`git add -A`
`git commit -m 'synapse detection added'
`git push origin dev`