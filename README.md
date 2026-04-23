# TRR289 A13

## ℹ️ Information
*This repository is the Github sibling of the corresponding [DataLad](https://www.datalad.org/) dataset, i.e. it **does not** contain the data itself.*
The GitHub sibling, nevertheless, provides insights into the general data structure (directory tree, filenames) and serves as a starting point to download, share and discuss the dataset.
 Data is in BIDS format and may include behavioral, questionnaire and derivative data, too.
Data is stored in a special S3 remote provided by [Coscine](https://coscine.rwth-aachen.de/) and can't be downloaded without the dataset specific secret token.
Token is available at project Z03 for members of TRR289 and collaborators upon reasonable request.

See `dataset_description.json` for project related meta-data.

## ⬇️ How to download dataset

#### 1. Install it with DataLad based on the github handle
This does not download the actual data, only the gin-annex "skeleton".
```bash
datalad install -s git@github.com:pni-data/<dataset_name>.git <dataset_name>
datalad siblings configure -s origin --publish-depends coscine-rds-s3
```
#### 2. Set up the security token to access the actual data
Token is available at project Z03 for members of TRR289 and collaborators upon reasonable request.
```bash
export AWS_ACCESS_KEY_ID="XXXXX-XXXX-XXXX-XXXX-XXXX"
export AWS_SECRET_ACCESS_KEY="XXXXXXXX"
```

#### 2. Change to the dataset directory and download the file(s) you want
You can selectively download what you need (e.g. derivatives only).
```bash
cd <dataset_name>
datalad get <path/to/file*>
```

Comments added by the SFB289 Z03 project coordinators
====================================================================

General Comments
--------------------------------------------------------------------
ToDo:

description of the dataset,including link to the openly available SFB proposal/some publication
eg: This dataset was acquired by the team of the SFB289 XX project. It includes YY subjects and the common sequences within the SFB289 project, namely a high resolution T1w, resting state fMRI, 133 direction multi shell DWI, and 2 fieldmaps for the functional data (one reversed phase encoding direction, one Siemens deafult fieldmap sequnce) and one fieldmap for the DWI (reversed field encoding direction). An additional reference image of the resting state fMRI is included without multiband factor.

Questionnaires data are also acquired and can be found in the ... fodler.

The proposal can be found here: link

The BIDS conversion was done with heudiconv by the XX project coordinators and/or supported by the Z03 project coordinators.

Defacing
--------------------------------------------------------------------
Defacing was done by the Z03 cooridnator.
Pydeface was used on all anatomical images to ensure deindentification of subjects. The code
can be found at https://github.com/poldracklab/pydeface

Known Issues
--------------------------------------------------------------------
N/A ToDo

--------------------------------------------------------------------

## bids-validator@1.13.1
	[33m1: [WARN] Not all subjects contain the same files. Each subject should contain the same number of files with the same naming unless some files are known to be missing. (code: 38 - INCONSISTENT_SUBJECTS)[39m
		./sub-C2412XBKE/func/sub-C2412XBKE_task-rest_run-02_bold.json
			This file is missing for subject sub-C2412XBKE, but is present for at least one other subject.
			Evidence: Subject: sub-C2412XBKE; Missing file: sub-C2412XBKE_task-rest_run-02_bold.json
		./sub-C2412XBKE/func/sub-C2412XBKE_task-rest_run-02_bold.nii.gz
			This file is missing for subject sub-C2412XBKE, but is present for at least one other subject.
			Evidence: Subject: sub-C2412XBKE; Missing file: sub-C2412XBKE_task-rest_run-02_bold.nii.gz
		./sub-C81K393N4/func/sub-C81K393N4_task-rest_run-02_bold.json
			This file is missing for subject sub-C81K393N4, but is present for at least one other subject.
			Evidence: Subject: sub-C81K393N4; Missing file: sub-C81K393N4_task-rest_run-02_bold.json
		./sub-C81K393N4/func/sub-C81K393N4_task-rest_run-02_bold.nii.gz
			This file is missing for subject sub-C81K393N4, but is present for at least one other subject.
			Evidence: Subject: sub-C81K393N4; Missing file: sub-C81K393N4_task-rest_run-02_bold.nii.gz
		./sub-CAEB5M245/func/sub-CAEB5M245_task-rest_run-02_bold.json
			This file is missing for subject sub-CAEB5M245, but is present for at least one other subject.
			Evidence: Subject: sub-CAEB5M245; Missing file: sub-CAEB5M245_task-rest_run-02_bold.json
		./sub-CAEB5M245/func/sub-CAEB5M245_task-rest_run-02_bold.nii.gz
			This file is missing for subject sub-CAEB5M245, but is present for at least one other subject.
			Evidence: Subject: sub-CAEB5M245; Missing file: sub-CAEB5M245_task-rest_run-02_bold.nii.gz
		./sub-CC878XK84/dwi/sub-CC878XK84_run-01_dwi.bval
			This file is missing for subject sub-CC878XK84, but is present for at least one other subject.
			Evidence: Subject: sub-CC878XK84; Missing file: sub-CC878XK84_run-01_dwi.bval
		./sub-CC878XK84/dwi/sub-CC878XK84_run-01_dwi.bvec
			This file is missing for subject sub-CC878XK84, but is present for at least one other subject.
			Evidence: Subject: sub-CC878XK84; Missing file: sub-CC878XK84_run-01_dwi.bvec
		./sub-CC878XK84/dwi/sub-CC878XK84_run-01_dwi.json
			This file is missing for subject sub-CC878XK84, but is present for at least one other subject.
			Evidence: Subject: sub-CC878XK84; Missing file: sub-CC878XK84_run-01_dwi.json
		./sub-CC878XK84/dwi/sub-CC878XK84_run-01_dwi.nii.gz
			This file is missing for subject sub-CC878XK84, but is present for at least one other subject.
			Evidence: Subject: sub-CC878XK84; Missing file: sub-CC878XK84_run-01_dwi.nii.gz
		./sub-CC878XK84/func/sub-CC878XK84_task-rest_run-02_bold.json
			This file is missing for subject sub-CC878XK84, but is present for at least one other subject.
			Evidence: Subject: sub-CC878XK84; Missing file: sub-CC878XK84_task-rest_run-02_bold.json
		./sub-CC878XK84/func/sub-CC878XK84_task-rest_run-02_bold.nii.gz
			This file is missing for subject sub-CC878XK84, but is present for at least one other subject.
			Evidence: Subject: sub-CC878XK84; Missing file: sub-CC878XK84_task-rest_run-02_bold.nii.gz
		./sub-CCA9BXB8K/func/sub-CCA9BXB8K_task-rest_run-02_bold.json
			This file is missing for subject sub-CCA9BXB8K, but is present for at least one other subject.
			Evidence: Subject: sub-CCA9BXB8K; Missing file: sub-CCA9BXB8K_task-rest_run-02_bold.json
		./sub-CCA9BXB8K/func/sub-CCA9BXB8K_task-rest_run-02_bold.nii.gz
			This file is missing for subject sub-CCA9BXB8K, but is present for at least one other subject.
			Evidence: Subject: sub-CCA9BXB8K; Missing file: sub-CCA9BXB8K_task-rest_run-02_bold.nii.gz
		./sub-CFSE5E7K5/func/sub-CFSE5E7K5_task-rest_run-02_bold.json
			This file is missing for subject sub-CFSE5E7K5, but is present for at least one other subject.
			Evidence: Subject: sub-CFSE5E7K5; Missing file: sub-CFSE5E7K5_task-rest_run-02_bold.json
		./sub-CFSE5E7K5/func/sub-CFSE5E7K5_task-rest_run-02_bold.nii.gz
			This file is missing for subject sub-CFSE5E7K5, but is present for at least one other subject.
			Evidence: Subject: sub-CFSE5E7K5; Missing file: sub-CFSE5E7K5_task-rest_run-02_bold.nii.gz
		./sub-CHG17Z5VU/func/sub-CHG17Z5VU_task-rest_run-02_bold.json
			This file is missing for subject sub-CHG17Z5VU, but is present for at least one other subject.
			Evidence: Subject: sub-CHG17Z5VU; Missing file: sub-CHG17Z5VU_task-rest_run-02_bold.json
		./sub-CHG17Z5VU/func/sub-CHG17Z5VU_task-rest_run-02_bold.nii.gz
			This file is missing for subject sub-CHG17Z5VU, but is present for at least one other subject.
			Evidence: Subject: sub-CHG17Z5VU; Missing file: sub-CHG17Z5VU_task-rest_run-02_bold.nii.gz
		./sub-CMET9G289/func/sub-CMET9G289_task-rest_run-02_bold.json
			This file is missing for subject sub-CMET9G289, but is present for at least one other subject.
			Evidence: Subject: sub-CMET9G289; Missing file: sub-CMET9G289_task-rest_run-02_bold.json
		./sub-CMET9G289/func/sub-CMET9G289_task-rest_run-02_bold.nii.gz
			This file is missing for subject sub-CMET9G289, but is present for at least one other subject.
			Evidence: Subject: sub-CMET9G289; Missing file: sub-CMET9G289_task-rest_run-02_bold.nii.gz
		./sub-CMXFHJVGX/func/sub-CMXFHJVGX_task-rest_run-02_bold.json
			This file is missing for subject sub-CMXFHJVGX, but is present for at least one other subject.
			Evidence: Subject: sub-CMXFHJVGX; Missing file: sub-CMXFHJVGX_task-rest_run-02_bold.json
		./sub-CMXFHJVGX/func/sub-CMXFHJVGX_task-rest_run-02_bold.nii.gz
			This file is missing for subject sub-CMXFHJVGX, but is present for at least one other subject.
			Evidence: Subject: sub-CMXFHJVGX; Missing file: sub-CMXFHJVGX_task-rest_run-02_bold.nii.gz
		./sub-CSJXYW83E/func/sub-CSJXYW83E_task-rest_run-02_bold.json
			This file is missing for subject sub-CSJXYW83E, but is present for at least one other subject.
			Evidence: Subject: sub-CSJXYW83E; Missing file: sub-CSJXYW83E_task-rest_run-02_bold.json
		./sub-CSJXYW83E/func/sub-CSJXYW83E_task-rest_run-02_bold.nii.gz
			This file is missing for subject sub-CSJXYW83E, but is present for at least one other subject.
			Evidence: Subject: sub-CSJXYW83E; Missing file: sub-CSJXYW83E_task-rest_run-02_bold.nii.gz
		./sub-CT2T4PEG6/func/sub-CT2T4PEG6_task-rest_run-02_bold.json
			This file is missing for subject sub-CT2T4PEG6, but is present for at least one other subject.
			Evidence: Subject: sub-CT2T4PEG6; Missing file: sub-CT2T4PEG6_task-rest_run-02_bold.json
		./sub-CT2T4PEG6/func/sub-CT2T4PEG6_task-rest_run-02_bold.nii.gz
			This file is missing for subject sub-CT2T4PEG6, but is present for at least one other subject.
			Evidence: Subject: sub-CT2T4PEG6; Missing file: sub-CT2T4PEG6_task-rest_run-02_bold.nii.gz

[36m	Please visit https://neurostars.org/search?q=INCONSISTENT_SUBJECTS for existing conversations about this issue.[39m

	[33m2: [WARN] Not all subjects/sessions/runs have the same scanning parameters. (code: 39 - INCONSISTENT_PARAMETERS)[39m
		./sub-CC878XK84/fmap/sub-CC878XK84_acq-dwi_dir-PA_run-01_epi.nii.gz
			 The most common set of dimensions is: 132,128,76,2 (voxels), This file has the dimensions: 128,132,76,2 (voxels).
		./sub-CQNA9W3A6/func/sub-CQNA9W3A6_task-rest_run-01_bold.nii.gz
			 The most common set of dimensions is: 76,76,44,450 (voxels), This file has the dimensions: 76,76,44,41 (voxels).

[36m	Please visit https://neurostars.org/search?q=INCONSISTENT_PARAMETERS for existing conversations about this issue.[39m

        [34m[4mSummary:[24m[39m                 [34m[4mAvailable Tasks:[24m[39m                     [34m[4mAvailable Modalities:[39m[24m 
        257 Files, 2.97GB        rest                                 MRI                   
        12 - Subjects            TODO: full task name for rest                              
        1 - Session                                                                         


[36m	If you have any questions, please post on https://neurostars.org/tags/bids.[39m
