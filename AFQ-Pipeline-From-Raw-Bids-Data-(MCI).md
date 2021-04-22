# Step 1: Set up subject folders, generate ACPC aligned files
Set up the subjects folders in your working directory (mine was /work/mindlab/Projects/mci/mci_afq/subjects). You will need to copy the  bval, bvec, json, and raw nifti files from the rab_bids dwi directory (something like /work/mindlab/NUBIC/MCI_study/raw_bids/sub-001/dwi) and the T1w file (something like /work/mindlab/NUBIC/MCI_study/raw_bids/sub-001/anat/sub-01_run-02_T1w.nii.gz. I did this using [copy_subject_files.sh](https://github.com/mind-lab-bos/DTI_analysis_AFQ/blob/main/preprocessing/mci/copy_subject_files.sh).

You will need to AC-PC (anterior commissure and posterior commissure) align the FA image to generate a T1 image. Use `mrAnatAverageAcpcNifti` for this (you will need to manually select the AC, PC, and midsaggital points). I did this using [align_ACPC.m](https://github.com/mind-lab-bos/DTI_analysis_AFQ/blob/main/preprocessing/mci/align_ACPC.m).

Check your dt6.mat files using `dtiFiberUI` and loading in one of the dt6 files. Put an ROI in the splenium of the corpus callosum which should be red (ROIS > new) and tract from it (Fibers > Track from current ROI). Tractography should follow the shape of the corpus callosum!

# Step 2: Preprocess with dtilnit (generates dt6.mat files)
I used [makedt6.m](https://github.com/mind-lab-bos/DTI_analysis_AFQ/blob/main/preprocessing/mci/makedt6.m) to generate dt6.mat files and preprocess the data with dtilnit. Make sure to choose the raw nifti file that was copied and the ACPC aligned T1w file in the popup! This step takes around 20-30 minutes per subject.

I ended up writing scripts to run them for multiple participants at once via Discovery. The files are located [here](https://github.com/mind-lab-bos/DTI_analysis_AFQ/tree/main/preprocessing/mci/dtiInit) and can be run using `./dtiInit.sh` via command line. Some good references for this are [Naomi J. Goodrich-Hunsaker, Ph.D at the University of Calgary's examples](https://bookdown.org/u0243256/arc/automatic-fiber-quantification.html)

If you get an error in dtiCheckMotion (line 64), try this: change line 41 to `if ~isgraphics(fh)` instead. This worked for me.
 
# Step 3:  Run AFQ_run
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

# Step 4:  Plot/Visualize results

After running `AFQ_run`, you will have plots for each of the 20 tracts with the group mean +/- 1 standard error of the mean. Each group is on the same plot in a different color. I saved these plots in `/work/mindlab/Projects/fitkids2mus/AFQ_analysis/AFQ_run_output/figures`

Tract diffusion profiles will also be plotted for each patient with respect to the control group norms as well. with afq.params.cutoff (10, 90 in my case) as the width of the outer confidence interval in percentiles to plot for the norms. I saved these plots to `/work/mindlab/Projects/fitkids2mus/AFQ_analysis/AFQ_run_output/figures/abnormal_vs_control`

# Step 5: Render tracts

See [the AFQ_RenderFibers.m code](https://github.com/yeatmanlab/AFQ/blob/master/3Dmesh/AFQ_RenderFibers.m) for all the different options.

I adapted the AFQ_RenferFibers.m code to write[export_individual_tracts.m](https://github.com/mind-lab-bos/DTI_analysis_AFQ/blob/main/export_individual_tracts.m) because I was interested in comparing individual images for each tract (especially the SLF and arcuates) to the mrDiffusion tracking.

# Step 6: Export Results

Using AFQ_exportData.m, I exported the data for each group. I first extracted the musicians data using `sub_ids = sub_dirs(logical(sub_group))` `AFQ_exportData(patient_data, [AFQdata '/musicians_results'], 'fa', sub_ids);` and repeated this for the nonmusicians data after running `sub_ids = subdirs` and manually deleting the first 33 subject IDs who were musicians, then running `AFQ_exportData(patient_data, [AFQdata '/control_results'], 'fa', sub_ids);` . The results will be sitting in the AFQ installation folder under the data directory.

# Helpful sites:
[Example of the pipeline for one subject with expected output](http://yeatmanlab.github.io/AFQ/tutorials/AFQ_example)