Welcome to the DTI_analysis_AFQ wiki!

When running jobs via Discovery, use `srun --partition=short --nodes=1 --ntasks=1 --pty --export=All --mem=16GB --time=08:00:00 /bin/bash` to prevent taking resources from other users at the login node

# Step 1: Install programs (Vistasoft, AFQ, SPM, SPM updates)

**In terminal:**
`wget https://www.fil.ion.ucl.ac.uk/spm/download/restricted/eldorado/spm12.zip`

`wget http://www.fil.ion.ucl.ac.uk/spm/download/spm12_updates/spm12_updates_r7771.zip`

See here for more: https://en.wikibooks.org/wiki/SPM/Installation_on_64bit_Linux

**In terminal:**
`cd /work/mindlab/Projects/fitkids2mus/matlabprograms`
`unzip spm12.zip`
`git clone https://github.com/ToolboxHub/ToolboxToolbox.git`

Follow Instructions: https://github.com/ToolboxHub/ToolboxToolbox#installation
`cp -p (where-you-cloned-it)/ToolboxToolbox/sampleStartup.m (your-userpath)/startup.m`

**In Matlab (I did this via DiscoveryOnDemand with a MATLAB interactive session, 32 GB RAM, GPU checked):**
`newpath = '/work/mindlab/Projects/fitkids2mus/matlabprograms`
`userpath(newpath)`
`startup`

Test toolboxes installed using these commands and compare output at https://github.com/ToolboxHub/ToolboxToolbox#installation
`which master.txt`

**If you get a connection error with Github, you can install them manually via command line:**
`cd /work/mindlab/Projects/fitkids2mus/matlabprograms/toolboxes`
`git clone https://github.com/ToolboxHub/ToolboxRegistry`
`git clone https://github.com/ToolboxHub/sample-repo`

**But this is not feasible! File a ticket with RC and they will fix the connection error (detail the error, they will fix something on their end). Now back to MATLAB to test, the test commands work after filing a ticket with RC!!**
`tbUse('vistasoft');` should give the appropriate output now!

Check if SPM works via MATLAB. Running `spm` should install everything needed.
`addpath /work/mindlab/Projects/fitkids2mus/matlabprograms/spm12`
`spm`

I also made a startup.m file adapted from the Vistasoft startup.m provided to take me directly to where my MATLAB programs are installed when I open MATLAB. It also adds SPM, AFQ, and Vistasoft to my path automatically.