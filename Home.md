Welcome to the DTI_analysis_AFQ wiki!

When running jobs via Discovery, use `srun --partition=short --nodes=1 --ntasks=1 --pty --export=All --mem=16GB --time=08:00:00 /bin/bash` to prevent taking resources from other users at the login node

# Step 1: Install programs (Vistasoft, AFQ, SPM, SPM updates)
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

# Step 2: convert FSL preprocessed files and generate a dt6.mat file for each subject
[makedt6.mat](https://github.com/mind-lab-bos/DTI_analysis_AFQ/blob/main/preprocessing/makedt6.m) is how I did this. Start in the folder containing all your subject folders (/work/mindlab/Projects/fitkids2mus/matlabprograms/original_data in my case) and you can run the code through the MATLAB GUI.

You will need to AC-PC (anterior commissure and posterior commissure) align the FA image to generate a T1 image. Use `mrAnatAverageAcpcNifti` for this (you will need to manually select the AC, PC, and midsaggital points). Use the output file, 'average.nii.gz' as the T1 aligned image in `dtiMakeDt6FromFsl`

Check your dt6.mat files using `dtiFiberUI` and loading in one of the dt6 files. Put an ROI in the splenium of the corpus callosum which should be red (ROIS > new) and tract from it (Fibers > Track from current ROI). Tractography should follow the shape of the corpus callosum!

# Step 3: rename if not named dt6.mat
My dt6.mat files were names sub???_1_dfit_dt6.mat, but this won't be recognized if you try to run AFQ functions. If you have the same issue, run [rename_dt6.sh](https://github.com/mind-lab-bos/DTI_analysis_AFQ/blob/main/preprocessing/rename_dt6.sh) to rename the files.

# Step 4:  create afq structure and run AFQ_run
Use AFQ_Create to change any parameters you want to alter. I changed sub_dirs, sub_group, and outdir using the following commands in the MATLAB command window:

`sub_dirs = fileread('sub_dirs.txt');`
`sub_dirs = regexp(sub_dirs, '\r\n|\r|\n', 'split');`

`sub_group=[1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0];`

`outdir='/work/mindlab/Projects/fitkids2mus/AFQ_analysis/AFQ_run_output'`

`afq=AFQ_Create('sub_dirs', sub_dirs, 'sub_group', sub_group, 'outdir', outdir)`

Run `[afq, patient_data, control_data, norms, abn, abnTracts] = AFQ_run(sub_dirs, sub_group, afq)` after initializing sub_dirs as subject directory names and sub_groups as a vector of 0's and 1's depending on the group (in my case 0 was nonmusicians and 1 was musicians). If you get spm_normalise or spm_invDef errors, type these into the MATLAB command line or add it to your startup.m
`addpath(fullfile(spm('dir'),'toolbox','OldNorm'))`
`addpath(fullfile(spm('dir'),'toolbox','OldSeg'))`

I saved all the output variables to AFQ_run_ouput for easy future access (needed for step 6)

# Step 4:  Plot results

After running `AFQ_run`, you will have plots for each of the 20 tracts with the group mean +/- 1 standard error of the mean. Each group is on the same plot in a different color. I saved these plots in `/work/mindlab/Projects/fitkids2mus/AFQ_analysis/AFQ_run_output/figures`

Tract diffusion profiles will also be plotted for each patient with respect to the control group norms as well. with afq.params.cutoff (10, 90 in my case) as the width of the outer confidence interval in percentiles to plot for the norms. I saved these plots to `/work/mindlab/Projects/fitkids2mus/AFQ_analysis/AFQ_run_output/figures/abnormal_vs_control`

# Step 5: Render tracts

See [the AFQ_RenderFibers.m code](https://github.com/yeatmanlab/AFQ/blob/master/3Dmesh/AFQ_RenderFibers.m) for all the different options.

I adapted the AFQ_RenferFibers.m code to write[export_individual_tracts.m](https://github.com/mind-lab-bos/DTI_analysis_AFQ/blob/main/export_individual_tracts.m) because I was interested in comparing individual images for each tract (especially the SLF and arcuates) to the mrDiffusion tracking.

# Step 6: Export Results

Using AFQ_exportData.m, I exported the data for each group. I first extracted the musicians data using `sub_ids = sub_dirs(logical(sub_group))` `AFQ_exportData(patient_data, [AFQdata '/musicians_results'], 'fa', sub_ids);` and repeated this for the nonmusicians data after running `sub_ids = subdirs` and manually deleting the first 33 subject IDs who were musicians, then running `AFQ_exportData(patient_data, [AFQdata '/control_results'], 'fa', sub_ids);` . The results will be sitting in the AFQ installation folder under the data directory.

# Helpful sites:
[Example of the pipeline for one subject with expected output](http://yeatmanlab.github.io/AFQ/tutorials/AFQ_example)