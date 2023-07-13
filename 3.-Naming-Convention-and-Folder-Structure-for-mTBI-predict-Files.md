# 3.1 Structure of folders
* sub-[4-digit Subject number from BCTU]
  * ses-[2-digit session number][1-letter site code]
    * meg
      * sub-1001_ses-01[first letter of the site]_task-[task name]_run-[2-digit run number]_meg.fif / .ds
    * beh
    * stim
    * anat
    * func
    * dwi
    * fmap
* Derivatives
  * sub
    * ses	
# 3.2 Naming conventions according to file type
* subject ID: 
  * 4-digit Subject number
    * this code will be assigned to be participant by BCTU
* session ID:
  * 2-digit session code:
    * session number for each participant (01 to 06 for validation study)
  * 1-letter MEG site ID:

| Site       	| Letter 	|
|------------	|--------	|
| Aston      	| A      	|
| Birmingham 	| B      	|
| Nottingham 	| N      	|

* task ID:
  * use the names below for each task:

| Task                      	| Code    	|
|---------------------------	|---------	|
| Resting State             	| rest    	|
| Empty Room                	| noise   	|
| Spatial Attention         	| SpAtt   	|
| Choice Reaction Task      	| CRT     	|
| Emotional Face Perception 	| EmoFace 	|

* run ID:
  * 2-digit number according to the number of visit
    * starting from 01 for the first run of that task to 10 for the tenth run (need be)

The remaining parts of the file name will be automatically added when using BIDS format

# 3.3 Example of one folder containing MEG and MRI data from the first participant, first session, Birmingham
* sub-1001
  * ses-01B
    * meg
      * sub-1001_ses-01B_task-spatt_run-01_meg.fif/ .ds
      * sub-1001_ses-01B_task-noise_run-01_meg.json
      * sub-1001_ses-01B_task-CRT_run-01_headshape.pos
      * sub-1001_ses-01B_task-emoface_run-01_events.tsv
      * sub-1001_ses-01B_task-rest_run-02_channels.tsv
      * sub-1001_ses-01B_task-rest_run-02_eyetracking.edf
    * beh
    * stim
    * anat
      * sub-1001_ses-01B_FLAIR_run-01.json
      * sub-1001_ses-01B_FLAIR_run-01.nii.gz
      * sub-1001_ses-01B_T1W_run-01.nii.gz
      * sub-1001_ses-01B_T1W_run-01.json
    * func
      * sub-1001_ses-01B_task-CRT_run-01_bold.nii.gz
      * sub-1001_ses-01B_task-CRT_run-01_bold.json
      * sub-1001_ses-01B_task-CRT_run-01_events.tsv
    * dwi
    * fmap
* Derivatives
  * sub-1001
    * ses-01B