# Preprocessing
### Background:

Files are stored on the MEG server called Sinhue. To get access to this server, email Dimitrios Pantazis pantazis@mit.edu. Department wide preprocessing, like maxfilter, is done on sinhue. Then, we move files to openmind to do more detailed processing. For information on openmind see [openmind's github](https://github.mit.edu/MGHPCC/OpenMind/wiki)

## Step 1: Maxfilter raw data on Sinhue, then transfer to Openmind/evnode

i) From a terminal, enter Sinhue (server where MEG data is saved). 
- ssh user_name@sinhue1.mit.edu

ii) cd to folder where MEG data gets saved, and make sure you see the relevant fif files. 
- cd /data/neuro-data/<protocol_name>/<iarpa_subject>/<<date>date>/<<subject>subject>

E.G. cd /data/neuro-data/iarpa_concept/iarpa_01/170216/004_FED_20170216_MEG

iii) Rename files so they match the naming convention FED_MEG_YYYYMMDDx_exptname

iii) Run maxfilter (standard filtering algorithm)  
- /opt/neuromag/bin/util/maxfilter -f *current_file.fif* -st -trans *file1.fif* -movecomp

*For longer MEG tasks there will probably be multiple fif files. E.G:   
FED_MEG_20200713a_expt.fif  
FED_MEG_20200713a_expt-1.fif  
FED_MEG_20200713a_expt-2.fif

*If only one fif file exists for a task, then current_file = file1

Run maxfilter once per file:   
- /opt/neuromag/bin/util/maxfilter -f FED_MEG_20200713a_expt.fif -st -trans FED_MEG_20200713a_expt.fif -movecomp  
- /opt/neuromag/bin/util/maxfilter -f FED_MEG_20200713a_expt-1.fif -st -trans FED_MEG_20200713a_expt.fif -movecomp  
- /opt/neuromag/bin/util/maxfilter -f FED_MEG_20200713a_expt-2.fif -st -trans FED_MEG_20200713a_expt.fif -movecomp  

Output will look like:   
FED_MEG_20200713a_expt_tsss_mc.fif  
FED_MEG_20200713a_expt-1_tsss_mc.fif  
FED_MEG_20200713a_expt-2_tsss_mc.fif  

iv_a) First create a folder in openmind in which you want to copy the tsss files, and then copy the tsss files into that folder in openmind /mindhive/evlab/u/Shared/MEG/<subject>/fif  
- scp apongos@sinhue1.mit.edu:/data/neuro-data/iarpa_concept/iarpa_01/170216/
FED_MEG_20200713a_expts_tsss_mc.fif apongos@evnode.mit.edu:/mindhive/evlab/u/Shared/MEG/Subjects/004_FED_20170216_MEG/FED_MEG_20200713a_expt_tsss_mc.fif


## Step 2: Preprocess raw data
### Background
Our pipeline uses brainstorm, for more documentation on brainstorm's github see https://github.com/brainstorm-tools/brainstorm3/tree/master/toolbox/process/functions

Also available are brainstorm tutorials for high level explanations:
https://neuroimage.usc.edu/brainstorm/Tutorials/Scripting

### Create a protocol
i) If you made a new experiment, make a new protocol. First open the brainstorm GUI:
* cd /mindhive/evlab/u/Shared/MEG/brainstorm/brainstorm3  
* open matlab through an interactive [session](https://github.mit.edu/MGHPCC/OpenMind/wiki/How-to-get-an-interactive-session%3F). You must use matlab2015, for the preprocessing scripts, otherwise the script fails to load files. (However, I am actively testing with matlab2019a, since Dimitrios highly recommended updating brainstorm). 
* run in matlab >> brainstorm 
* file --> New protocol  
* Protocol name = expt name_<subject> (e.g. MDMath)  

-Set anatomy path to /mindhive/evlab/u/Shared/MEG/brainstorm_db/protocol_name/anat  
-Set data path to /mindhive/evlab/u/Shared/MEG/brainstorm_db/protocol_name/data

If you are visiting an old protocol, file --> load protocol.


### NOTE:

The paths above were set via recommendation from Dimitrios and brainstorm documentation (brainstorm files should exist under the brainstorm_db directory). Do not delete or rename files/directories in the terminal, only edit files using the brainstorm GUI, otherwise this will confuse brainstorm.
[[https://github.com/EvLabRepo/MEG-Analysis-Pipeline/blob/master/images/Screen%20Shot%202020-02-06%20at%203.32.45%20PM.png|alt=octocat]]

Also, if you are new to brainstorm on openmind, you have to change your tmp folder to a location with more than 10Gb of storage. Change this on the brainstorm GUI, File -> Edit Preferences -> and change Temporary directory directory path.


### Preprocess
ii) In the same matlab session, cd to /Shared/MEG/Analysis/Useful_Scripts_MEG_Pipeline_2020 and run preprocess_with_brainstorm_newpipeline2020.m 

Function parameters:
- expt = experiment name
- RawFilePath = path to fif files
- fileNames = cell array of fif file names
- epochTime = time before and after trigger onset to include in the amount of data per trigger. 
- notchwin = notch filter depending on data origin (48:52 EU 58:62 US) signal coming from wires
- delay_sec = if needed, you can add a number of ms to correct for project offset, can be 0, unit is seconds so [0.026]


E.G.
- expt = 'concepts'
- RawFilePath = '~/../Shared/MEG/Subjects/004_FED_20170216_MEG/fif/'
- fileNames = {'MEG_004_concepts_tsss_mc.fif' ; 'MEG_004_concepts-1_tsss_mc.fif' ; 'MEG_004_concepts-2_tsss_mc.fif'};
- epochTime = [-0.5, 1] %from -500ms to 1000ms relative to trigger onset

## Step 3: Fix triggers

Unfortunately the MEG likes to spit out extra triggers (about 7 in 10,000). In response, Dimitrios wrote lines of code to fix some of these cases which can be found [here](https://www.dropbox.com/s/iblrtvzef3f6t4y/fix_triggers_bst_script.m?dl=0). To see how this fits into the pipeline, find section fix spurious code events in preprocess_with_brainstorm_newpipeline_2020(). You should check that your events match what you expect. If they are not fixed even after running Dimitrios's code, you may have to make your own fix_triggers script.

Function parameters: 
-Subject 
-Experiment 


## Step 4: Create raster labels

raster = structure with a list of condition labels (individual words, parts of speech, any sort of manipulation) and corresponding MEG data

i) Make raster labels 
- The raster labels file used as input into convert_to_raster (step 5) must contain labels for all of the stimuli corresponding to trigger 1, followed by trigger 2, then trigger 3, etc. as they appeared chronologically throughout the experiment. So if a subject saw these three sentences in the following order (6 words/triggers each):

Joanne went to the park yesterday.  
Aaron threw the ball to shore.  
Roses are actually not always red.  

Then raster_labels.words = {'Joanne' 'Aaron' 'Roses' 'went' 'threw' 'are' 'to' 'the' 'actually' ...... 'yesterday' 'shore' 'red'}

To make the raster labels file:
- Make sure the behavioral output files are in /Shared/MEG/Behavioral/Output_<<expt>expt>/<<subject>subject>/
- cd /Shared/MEG/Analysis and run make_raster_labels_<expt_name> . 
Function parameters:
-Subject

Output: raster_labels.mat in subject's expt dir

*IMPORTANT: Check that the number of triggers (use count_trigs) = the length of raster_labels

## Step 5: Make rasters

What are rasters?  
-One raster file is generated per MEG channel (306)  
-Each raster is a structure containing:   
i) raster_labels, which is a structure containing lists of different experimental conditions (sentences vs. nonwords, hard vs. easy, etc.).  
ii) raster_data, which contains time-course data (every 1ms) for each entry in raster_labels.

cd /Shared/MEG/Analysis and run convert_to_raster_good

Function parameters:
- brainstorm_db = brainstorm database
- protocol = name of brainstorm protocol for expt
- raster_labels_file = name of raster labels file (raster_labels.mat)
- raster_folder = output directory
- time = duration of epochTime (if epochTime = –500:1000ms, then time = 1501)
- triggers = array from 1 : number of triggers used.
 
E.G.
- brainstorm_db = '~/../Shared/MEG/brainstorm/brainstorm_db';
- protocol = '004_FED_20170216_MEG';
- raster_labels_file = '~/../Shared/MEG/Subjects/004_FED_20170216_MEG/concepts180/raster_labels.mat';
- raster_folder = '~/../Shared/MEG/Subjects/004_FED_20170216_MEG/concepts180/rasters';
- time = 1501;
- triggers = [1:9];

This should output one raster file per MEG channel into the raster folder. Each raster file contains a structure with labels and corresponding data, so they're organized for the neural decoding toolbox or other analyses.

## Step 6: Removing artifacts detected by Rose's ICA scripts and brainstorm's SSP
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
Remember to remove heartbeats and blinks for both MEG and GRAD sensors. 

## Step 7: Getting trigger times and creating preliminary multivariate datafiles (langloc)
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

## Step 9: Source localization 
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