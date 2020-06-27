# Preprocessing
### Background:

If you are new to the MEG space at BCS, information about the MEG data collection system can be found [here](https://www.dropbox.com/sh/b1ht4i9m1r0wfd1/AABUtNkiqWeo5yUlRTI-cBZJa?dl=0).

After you are done collecting data, raw MEG files are stored on the MEG server called Sinhue. To get access to this server, email Dimitrios Pantazis pantazis@mit.edu. Department wide preprocessing, like maxfilter, is done on sinhue. More detailed information on this can be found below. After maxfilter is done, move files to openmind to do evlab preprocessing. For information about openmind see [openmind's github](https://github.mit.edu/MGHPCC/OpenMind/wiki)

## Step 1: Maxfilter raw data on Sinhue, then transfer to Openmind/evnode

i) From a terminal, ssh into Sinhue. 
- `ssh user_name@sinhue1.mit.edu`

ii) cd to folder where MEG data gets saved, and make sure you see the relevant fif files. 
- `cd /data/neuro-data/<protocol_name>/<iarpa_subject>/<<date>date>/<<subject>subject>`

- E.G. `cd /data/neuro-data/iarpa_concept/iarpa_01/170216/004_FED_20170216_MEG`

iii) Rename files so they match the naming convention UID_FED_MEG_YYYYMMDDx_exptname

iii) Run maxfilter (standard filtering algorithm)  
- `/opt/neuromag/bin/util/maxfilter -f *current_file.fif* -st -trans *file1.fif* -movecomp`
   - For longer MEG tasks there will probably be multiple fif files. E.G:   
    FED_MEG_20200713a_expt.fif  
    FED_MEG_20200713a_expt-1.fif  
    FED_MEG_20200713a_expt-2.fif
   - If only one fif file exists for a task, then current_file = file1


- Run maxfilter once per file:   
  - `/opt/neuro mag/bin/util/maxfilter -f FED_MEG_20200713a_expt.fif -st -trans FED_MEG_20200713a_expt.fif -movecomp`  
  - `/opt/neuromag/bin/util/maxfilter -f FED_MEG_20200713a_expt-1.fif -st -trans FED_MEG_20200713a_expt.fif -movecomp`  
  - `/opt/neuromag/bin/util/maxfilter -f FED_MEG_20200713a_expt-2.fif -st -trans FED_MEG_20200713a_expt.fif -movecomp` 

Output will look like:   
> FED_MEG_20200713a_expt_tsss_mc.fif  
> FED_MEG_20200713a_expt-1_tsss_mc.fif  
> FED_MEG_20200713a_expt-2_tsss_mc.fif  

iv_a) First create a folder in openmind in which you want to copy the tsss files, and then copy the tsss files into that folder in openmind /mindhive/evlab/u/Shared/MEG/<subject>/fif  
- `scp apongos@sinhue1.mit.edu:/data/neuro-data/iarpa_concept/iarpa_01/170216/
FED_MEG_20200713a_expts_tsss_mc.fif apongos@evnode.mit.edu:/mindhive/evlab/u/Shared/MEG/Subjects/004_FED_20170216_MEG/FED_MEG_20200713a_expt_tsss_mc.fif`


## Step 2a: Create new Protocol
### Background
Our preprocessing pipeline uses brainstorm, for more documentation on brainstorm's [tutorials](https://neuroimage.usc.edu/brainstorm/Tutorials/Scripting) and [github](https://github.com/brainstorm-tools/brainstorm3/tree/master/toolbox/process/functions). For definition of terms like "protocol", familiarize yourself with the [tutorials](https://neuroimage.usc.edu/brainstorm/Tutorials/Scripting).


### Create a protocol
i) If you made a new experiment, make a new protocol. You should only have to do this once per experiment. First open the brainstorm GUI:
* `cd /mindhive/evlab/u/Shared/MEG/brainstorm2020`
* open matlab through an interactive [session](https://github.mit.edu/MGHPCC/OpenMind/wiki/How-to-get-an-interactive-session%3F).
* run the brainstorm initialization script in matlab `>> brainstorm`
* file --> New protocol  
* Protocol name = expt name_<subject> (e.g. MDMath)  

-Set anatomy path to /mindhive/evlab/u/Shared/MEG/brainstorm_db/protocol_name/anat  
-Set data path to /mindhive/evlab/u/Shared/MEG/brainstorm_db/protocol_name/data

If you are visiting an old protocol, file --> load protocol.


### NOTE:

The paths above were set via recommendation from Dimitrios and brainstorm documentation (brainstorm files should exist under the brainstorm_db directory). Do not delete or rename files/directories in the terminal, only edit files using the brainstorm GUI, otherwise this will confuse brainstorm.
[[https://github.com/EvLabRepo/MEG-Analysis-Pipeline/blob/master/images/Screen%20Shot%202020-02-06%20at%203.32.45%20PM.png|alt=octocat]]

Also, if you are new to brainstorm on openmind, you have to change your tmp folder to a location with more than 10Gb of storage. Change this on the brainstorm GUI, File -> Edit Preferences -> and change Temporary directory directory path.


## Step 2b: Preprocess
### Background
Notice the directory structure. 
![](https://github.com/EvLabRepo/MEG-Analysis-Pipeline/blob/master/images/preprocess_direct_structure.png)
There are project specific folders (i.e. langloc2020, MSIT, ect.) and three scripts for preprocessing. In summary, **preprocess_with_brainstorm_newpipeline_2020.m** is the wrapper script that does low-pass, high-pass, notch filter, and artifact detection. The script **get_conds_array_from_expt.m** lists project specific arrays of critical triggers codes, which should be updated if you have a new experiment. Finally, **Senosor_group_vs_indiv_masks_correl_oddeven_2020.m** is run after preprocessing to see which electrodes are significant. 

### Preprocessing script GUI
In the same matlab session, cd to /Shared/MEG/Analysis/Useful_Scripts_MEG_Pipeline_2020 and run 

`preprocess_with_brainstorm_newpipeline2020()`

Function parameters:
- expt = experiment name
- RawFilePath = path to fif files
- fileNames = cell array of fif file names
- epochTime = time before and after trigger onset to include in the amount of data per trigger. 
- notchwin = notch filter depending on data origin (48:52 EU 58:62 US) signal coming from wires
- delay_sec = if needed, you can add a number of ms to correct for project offset, can be 0, unit is seconds so [0.026]


E.G.
 - addpath('../')
 - expt = 'langloc2020';
 - RawFilePath = '/mindhive/evlab/u/Shared/MEG/Projects/langloc2020/';
 - fileNames = {'FED_MEG_20200112a_langloc_tsss_mc.fif'};
 - delay_sec = 0;

### Preprocessing sbatch
We can preprocess each subject at the same time using sbatch. To see a working example:

`cd /mindhive/evlab/u/Shared/MEG/Analysis/Useful_Scripts_MEG_Pipeline_2020/sbatch_preprocess/langloc2020/` 

`bash bash_preprocess_all_langloc2020.sh`

`squeue -u <mitid>' will print out the status of the jobs. It takes about 2.5 hrs.

You should find post preprocessing scripts populating in the brainstorm_db. Remember only brainstorm files should be saved here, and not files that make outside of brainstorm function calls; otherwise you will corrupt the database. You should find files populating in 
`/mindhive/evlab/u/Shared/MEG/brainstorm_db/<expt>/data/`. Also, only ever [delete files](https://neuroimage.usc.edu/brainstorm/Tutorials/CreateProtocol) using the brainstorm application (right-click -> file -> delete). If you want to rerun preprocessing on already processed subjects, it's better to just delete their files and rerun from the beginning. Depending on the process, when you rerun a process it could save duplicates, rewrite, or even skip if there is a file already there.

## Step 3: Removing artifacts via ICA and SSP
- In brainstorm expand subject folder, expand the most processed raw file (i.e. MEG_012_langloc_tsss_mc_low_high_notch -> [Raw | low (XXX Hz) etc] ), double click it to open processesing options in brainstorm panel. Once raw file is opened, the right panel should have Artifacts as selectable. 
- Select Artifacts -> Select Active Projectors 
![](https://github.com/EvLabRepo/MEG-Analysis-Pipeline/blob/master/images/ICA.png)
- For both MAG and GRAD, control-all compenents and display topography and signals.
![](https://github.com/EvLabRepo/MEG-Analysis-Pipeline/blob/master/images/ICA_topography.png)
- Remove blinks, heartbeat, and obvious artifacts. For example, SSP1 topography for this example looks like a blink because the location of the dipole moments are where the eyes are located. 
![](https://github.com/EvLabRepo/MEG-Analysis-Pipeline/blob/master/images/blinks.png)

- For an example of heartbeats, below are the topographies, ic4 looks similar to what we might expect. If ambiguous look at the  times series too! Notice how the timeseries has rhythmic spikes. [Here] (https://neuroimage.usc.edu/brainstorm/Tutorials/ArtifactsSsp#SSP:_Heartbeats) is a brainstorm tutorial for more information. 
![](https://github.com/EvLabRepo/MEG-Analysis-Pipeline/blob/master/images/heartbeat.png)
![](https://github.com/EvLabRepo/MEG-Analysis-Pipeline/blob/master/images/times_series_heartbeat.png)

### Note:
Remember to remove heartbeats and blinks for both MAG and GRAD sensors. 

## Convert brainstorm structs to crunch structs for Eghbal's pipeline.
### Background:
Although we could do most analyses directly in brainstorm, we wrote scripts to convert the brainstorm structs into a 'crunched' format so that we can readily use Eghbal's ECoG scripts on the MEG data. 
- matlab >> get_all_langloc2020_subjs_AllTime_blocks
- matlab >> crunch_all_langloc2020_subjs

## Step 4: Getting trigger times and creating preliminary multivariate datafiles (langloc)
### Background: 
For some analyses you might want to group subsets of triggers, and compare condition1 > condition2. Trigger data can be grabbed for programmatic manipulation if you go to a specific subject's @raw_* directory within the brainstorm_db, and load their data_0raw*.mat file.

- The following assume you have database/protocol loaded: /mindhive/evlab/u/Shared/MEG/brainstorm/brainstorm_db/
- In matlab >> addpath('/mindhive/evlab/u/Shared/MEG/Analysis')
- In matlab >> make_preunivariate_data_structs(<subjectID>, expt)
- In matab >> preprocess_with_brainstorm_importandunivar_13052019(<subjectID, expt)
- At the end you should now see difference file A-B where A is one condition and B is the other condition. 

Important brainstorm caveats here. If you ever stopped or re-ran preprocess_with_brainstorm_importandunivar_13052019 with an altered trigger/raster data structure, then old event markers have to be manually erased in the brainstorm GUI. One way to check this is to double-click MEG_012_langloc_tsss_mc_low_high_notch -> [Raw | low (XXX Hz) etc] ) and look at brainstorms "Events" panel. The event array sizes should match what you expect. If they do not match, right click, delete those events, and then re-run step 7.


# Analysis
## Step 8: Plotting Group and Indiv Masks using Rose's scripts
- The following assumes you are using Matlab >= 2017
- Exit brainstorm
- In matlab >> Sensor_groupvsindivmask_23052019(subjlist) where sublist is a cellarray of SubjIDs

## Step SL: Source localization 
The following assumes you ran free surfer recon-all on .nii files (see Everything_Else repo)
- Open new brainstorm in matlab >> /mindhive/evlab/u/Shared/MEG/brainstorm3_2019 
- Select brainstorm MRI panel.
- Right click, import anatomy folder
- Import root folder that free surfer recon-all creates.
- Line up fiducials (https://neuroimage.usc.edu/brainstorm/Tutorials/ImportAnatomy)
- Run in matlab >> /mindhive/evlab/u/Shared/MEG/Analysis/Source_main_contrast_23052019 
- Find the source model in MEG tab -> SubjID -> contrast -> Avg: Contrast -> dSPM: MEG ALL

# Resources from Dimitrios and his workshops

* https://cbmm.mit.edu/meg-workshop
* https://www.dropbox.com/sh/8ub923m94uxyucy/AABTqhTqq7AyPfzBb3-XiN7ga?dl=0