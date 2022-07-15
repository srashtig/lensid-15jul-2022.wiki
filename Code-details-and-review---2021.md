
[[_TOC_]]

# Introduction

The project aims to classify a pair of signals as strongly lensed or unlensed using machine learning model, which takes input as Q-transforms and Bayestar skymaps of the event pairs.

# Overview

The Machine learning model is trained using qtransforms and bayestar skymaps of the simulated lensed and unlensed events. We test it with Haris et al dataset(simulated) and compare it with the posterior overlap statistic, using ROC curves. The performance is only marginally poor than the posterior overlap statistic but the speed is a lot fast, as it does not require PE posteriors and estimation of KDEs.

The ML model predictions are compared to posterior overlap statistic results also for the O3a real events, by computing false alarm probabilities([notebook](https://git.ligo.org/srashti.goyal/strong-lensing-ml/-/blob/master/scripts/O3a_events/injections_ML/ML_blu_compare.ipynb)). Lastly, we make predictions for the O3b events using the ML model.

[**Project slides**](https://docs.google.com/presentation/d/10bIhtFae5RIJ3WBJg1Lcy7PueSKwxh1m2APRDN0w0PA/edit?usp=sharing)

[**Installation instructions**](https://git.ligo.org/srashti.goyal/strong-lensing-ml/-/wikis/Installation-instructions)

# Final Statement of Code Review

Can be found [here](https://git.ligo.org/srashti.goyal/lensid/-/wikis/Code-review-statement-for-lensid)
## Sign-off

Git Hash: 493ea099f42fc50d2cc081754d5395f57fafae76

 
* [:heavy_check_mark: ] Deep Chatterjee: 

* [:heavy_check_mark: ] Jean-Rene: 

# Code review plan

#### Package scripts

* Simulated data preparation: QTs, skymaps, Dataframes, injection parameters, BLU etc.
* Feature Extraction: Qtransforms and sky-features.
* Machine learning utilities.
* ML models: Training, Cross-validation, Optimisation, Testing, comparison with BLU, FPP computation.

#### O3: Real events analysis of lensid. Git repo: [lensid-ml-o3](https://git.ligo.org/srashti.goyal/lensid-ml-o3)

* Simulated events for background computation. For getting FAPs.
* Real events data download and preparation.
* Machine learning with O3a and O3b events. Comparison to BLU.
* subthreshold events?

#### Top level scripts: train-test workflow, data generation workflow.

## Package Scripts

### Data preparation
| Script | Short description | Status | git hash | Comment | final sign-off |
|--------|-------------------|--------|----------|---------|----------------|
| [qt_utils.py](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/package/lensid/utils/qt_utils.py) | helper script for injecting gaussian noise given a psd and waveform. Also plots and saves Qtransforms. | OK, OK-jrc | 32d0854b1a68cf21827e65ca1c36feb7ca53d0f5 | ---- | -------------- |
| [lensid_create_qts_lensed_injs.py](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/package/lensid/injections/lensid_create_qts_lensed_injs.py) | generates waveforms and q-transforms for simulated lensed events given a set of injection parameters, using analytical/O3a PSDs. Eg: `lensid_create_qts_lensed_injs -odir check -start 10 -n 3 -infile ~/lensid/data/injection_pars/haris-et-al/lensed_inj_data.npz -psd_mode 1 -qrange 2 -mode 2` | OK, OK-jrc | 32d0854b1a68cf21827e65ca1c36feb7ca53d0f5 | ------- | -------------- |
| [lensid_create_qts_unlensed_injs.py](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/package/lensid/injections/lensid_create_qts_unlensed_injs.py) | generates waveforms and q-transforms for simulated unlensed events given a set of injection parameters, using analytical/O3a PSDs. Eg: `lensid_create_qts_unlensed_injs -odir check -start 10 -n 3 -infile ~/lensid/data/injection_pars/haris-et-al/unlensed_inj_data.npz -psd_mode 1 -qrange 2 -mode 2` | OK, OK-jrc | 32d0854b1a68cf21827e65ca1c36feb7ca53d0f5 | ------- | -------------- |
| [lensid_create_lensed_df.py](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/package/lensid/injections/lensid_create_lensed_df.py) | generates dataframe containing tags for lensed simulated event pairs, with columns as img_0, img_1 and Lensing(=1). Eg: `lensid_create_lensed_df -odir check -outfile lensed.csv -start 10 -n 3 -infile ~/lensid/data/injection_pars/haris-et-al/lensed_inj_data.npz` | OK, OK-jrc | 32d0854b1a68cf21827e65ca1c36feb7ca53d0f5 | ------- | -------------- |
| [lensid_create_unlensed_df.py](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/package/lensid/injections/lensid_create_unlensed_df.py) | generates dataframe containing tags for pairs of unlensed simulated events, with columns as img_0, img_1 and Lensing(=0). Eg: `lensid_create_unlensed_df -odir check -outfile unlensed.csv -start 10 -n 3 -infile ~/lensid/data/injection_pars/haris-et-al/unlensed_inj_data.npz` | OK, OK-jrc | 32d0854b1a68cf21827e65ca1c36feb7ca53d0f5 | ------- | -------------- |
| [lensid_create_lensed_inj_xmls.py](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/package/lensid/injections/lensid_create_lensed_inj_xmls.py) | helper script that outputs LAL inj.xml file for lensed simulated events given the injection parameters for bayestar. | OK, OK-jrc | 32d0854b1a68cf21827e65ca1c36feb7ca53d0f5 | ------- | -------------- |
| [lensid_create_unlensed_inj_xmls.py](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/package/lensid/injections/lensid_create_unlensed_inj_xmls.py) | helper script that outputs LAL inj.xml file for unlensed simulated events given the injection parameters for bayestar. | OK, OK-jrc | 32d0854b1a68cf21827e65ca1c36feb7ca53d0f5 | ------- | -------------- |
| [lensid_create_bayestar_sky_lensed_injs.sh](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/package/scripts/lensid_create_bayestar_sky_lensed_injs.sh) | generates bayestar skymaps(.fits) for lensed simulated events, using analytical/O3a PSDs. Also converts them to cartesian format and save as .npz files. Eg: `lensid_create_bayestar_sky_lensed_injs.sh -o check -s 10 -n 3 -i ~/lensid/data/injection_pars/haris-et-al/lensed_inj_data.npz -p ~/lensid/data/PSDs/analytical_psd.xml` Note: if this does not work try running this before `export PATH=$HOME/.local/bin:$PATH` | OK-DC | 493ea099f42fc50d2cc081754d5395f57fafae76 | ------- | -------------- |
| [lensid_create_bayestar_sky_unlensed_injs.sh](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/package/scripts/lensid_create_bayestar_sky_unlensed_injs.sh) | generates bayestar skymaps(.fits) for unlensed simulated events, using analytical/O3a PSDs. Also converts them to cartesian format and save as .npz files. Eg: `lensid_create_bayestar_sky_unlensed_injs.sh -o check -s 10 -n 3 -i ~/lensid/data/injection_pars/haris-et-al/unlensed_inj_data.npz -p ~/lensid/data/PSDs/analytical_psd.xml` | OK-DC | 493ea099f42fc50d2cc081754d5395f57fafae76 | ------- | -------------- |
| [lensid_fits_to_cart.py](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/package/lensid/utils/lensid_fits_to_cart.py) | helper script for converting HealPix skymap format(.fits) to cartesian. | OK-DC | ac95f97e0c7e8d584b68ed364f353a5ed4bbb12d | need sanity check for hp.cartview during results review |  |
| [lensid_sky_injs_cart.py](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/package/lensid/injections/lensid_sky_injs_cart.py) | helper script for managing IO of fits_to_cart.py script for injection study | OK | 493ea099f42fc50d2cc081754d5395f57fafae76 | OK | -------------- |

### Features extraction, Train/test/predict utilities
| Script | Short description | Status | git hash | Comment | final sign-off |
|--------|-------------------|--------|----------|---------|----------------|
| [lensid_get_features_qts_ml.py](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/package/lensid/feature_extraction/lensid_get_features_qts_ml.py) | Script for calculating densenets output and other features from the Q-transforms images which go as input to "XGBoost with QTs model". Requires trained denset models for three detectors. Eg: `lensid_get_features_qts_ml -infile check/lensed.csv -outfile check/lensed_QTs.csv -dense_models_dir ~/lensid/saved_models/ -data_dir check` | -OK-DC, OK-jrc--- | f9b7075d0e6ca8db211a0c3e43299af1eb428410 | -------------- | -------------- |
| [lensid_get_features_sky_ml.py](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/package/lensid/feature_extraction/lensid_get_features_sky_ml.py) | Script for calculating features from the bayestar skymaps which go as input to "XGBoost with Skymaps" model. Eg: `lensid_get_features_sky_ml -infile check/lensed.csv -outfile check/lensed_sky.csv -data_dir check` | -OK-DC , OK-jrc | f9b7075d0e6ca8db211a0c3e43299af1eb428410 | -------------- | -------------- |
| [ml_utils.py](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/package/lensid/utils/ml_utils.py) | utility script containing all machine learning model functions for training, FAP computation, predictions etc. | OK | 493ea099f42fc50d2cc081754d5395f57fafae76 | Why is leakyrelu loaded? The logic of rfn(epoch) could be simplified.------- | -------------- |

### ML models: Training, Cross-validation, Optimisation, Testing, Comparison with BLU , Predictions
| Scripts | Short description | Status | git hash | Comment | final sign-off |
|---------|-------------------|--------|----------|---------|----------------|
| [train_densenets_qts.py](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/package/lensid/train_test/train_densenets_qts.py) | Train densenet with qtransform for a given detector. Eg: `python train_densenets_qts.py -lensed_df ~/strong-lensing-ml/data/dataframes/train/lensed.csv -unlensed_df ~/strong-lensing-ml/data/dataframes/train/unlensed_half.csv -odir dense_out/cit/ -epochs 10 -data_dir ~/alice_data_lensid/qts/train/`. Note: requires `tensorflow-gpu` to load CUDA libraries. | OK-DC; OK-jrc | a60740bb5a0cccb2be8e8184f16c0c7c93f8150b |  | ---------------- |
| [train_crossvalidate_test_XGB_qts.py](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/package/lensid/train_test/train_crossvalidate_test_XGB_qts.py) | Trains, cross-validate and compare to BLU "XGBoost with QTs" model. Requires dataframe that already has the input features calculated from the Qtransform images and trained DenseNets. `python train_crossvalidate_test_XGB_qts.py -help` | OK-DC; OK-jrc\\ | jrc: the values of the parameters of XGBoost could be documented. |  |  |
| [train_crossvalidate_test_XGB_sky.py](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/package/lensid/train_test/train_crossvalidate_test_XGB_sky.py) | Train, cross-validates and compare to BLU "XGBoost with Skymaps" model. Requires dataframe that already has the input features calculated from the Bayestar/PE skymaps. `python train_crossvalidate_test_XGB_sky.py -help` | OK-DC; OK-jrc | a60740bb5a0cccb2be8e8184f16c0c7c93f8150b |  |  |
| [test_combined_ML_results.py](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/package/lensid/train_test/test_combined_ML_results.py) | Test and compare to BLU overall ML model. Requires dataframes that already has the ML predictions calculated from the qts and skymaps. `python test_combined_ML_results.py -help` | OK-DC; OK-jrc | a60740bb5a0cccb2be8e8184f16c0c7c93f8150b |  |  |


## Top-level scripts: Training and testing workflow.
| Scripts | Short description | Status | git hash | Comment | final sign-off |
|---------|-------------------|--------|----------|---------|----------------|
| [condor_data_gen_train_test_config.py](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/train_test_workflow/condor_data_gen_train_test_config.py) | Generate Qtransforms, Dataframes, Bayestar skymaps for training and testing given the injection parameters using condor dag jobs submission. Note: change `exec_file_loc` in the script according to your installation and `base_out_dir` as desired. | OK-jrc; OK-DC | 493ea099f42fc50d2cc081754d5395f57fafae76 | --------- | ---------------- |
| [config_train_test_workflow.yaml](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/train_test_workflow/config_train_test_workflow.yaml) | config file for training and testing ML models. Note: change `base_out_dir` as desired. | OK-DC; question-jrc |  |  |  |
| [train_three_densenets.py](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/train_test_workflow/train_three_densenets.py) | Trains the three densenets, needs **config** file as input. Runs very fast on GPU systems. Optionally one can use condor to submit it as job. `python train_three_densenets.py` | OK-DC; OK-jrc | a60740bb5a0cccb2be8e8184f16c0c7c93f8150b |  | ---------------- |
| [condor_train_test_features_extraction.py](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/train_test_workflow/condor_train_test_features_extraction.py) | Extract sky and qts features of the training and testing dataset by condor dag jobs submission. Needs **config** file as input. | OK-DC; OK-jrc | 493ea099f42fc50d2cc081754d5395f57fafae76 | --------- | ---------------- |
| [train_test_XGBs.py](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/train_test_workflow/train_test_XGBs.py) | Train and test the QTs and Skymaps machine learning models, optionally compare to BLU. Needs **config** as input. Runs in <5 mins, optionally can be submitted using condor. | OK-jrc; OK-DC | a60740bb5a0cccb2be8e8184f16c0c7c93f8150b |  | ---------------- |

# Meetings

Topic: ML Lensing Review Time: This is a recurring meeting Meet anytime

Join Zoom Meeting <https://illinois.zoom.us/j/86072629011?pwd=RUVGRjQ5ZFJJR2c4cEZBUkU1KzFzUT09>

Meeting ID: 860 7262 9011 Password: 001303

### [Presentation Slides](https://docs.google.com/presentation/d/1PXBYRVfPlP9PKi5IAuXdChsY0Yo_MrMbxOYA1-sWvb8/edit?usp=sharing)

## 7 May 2021

* 6:30 PM IST, Fridays fixed for meetings.
* Presented Slides 1-13.
* We had a high-level discussion of the project.

### Action items:

* [x] Walk through the data generation process, including lensed and unlensed events simulations. - Overview of posterior overlap method.
* [x] Send Deep the Haris et al paper, and O3a lensing paper.

## 14 May 2021

* We had a discussion about the O3a strong lensing search, posterior overlap method, strong lensing theory and pipelines of O3b analysis.
* Presented Slides 14-31.
* Discussed ML workflow.

### Action items:

* [x] Plots of lensed and unlensed parameters used for training and testing.
* [x] Prepare QTs and bayestar skymaps generation scripts for review with along with the technical details.
* [x] Include scripts and description in review page.
* [x] Prepare training scripts.
* [x] Send the methods paper draft to Deep for reading.

## 21 May 2021

* We had a discussion about the methods paper.
* We talked about the notebooks required for review, data generation demonstration and diagnostics.

### Action items:

* [x] sequence of data gen/utility scripts
* [x] diagnostics on training/testing set (lensed and unlensed) , ref: <https://git.ligo.org/shaon.ghosh/EM_Bright_ML/-/tree/master/O2-HL-rates-injections>

## 28 May 2021

* Discussed [Data_generation_process.ipynb](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/review/lensid_data_generation_process.ipynb)
* Discussed [train_test_pars.ipynb](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/review/train_test_pars.ipynb)
* We went through the data generation scripts along with the diagnostic plots for training and testing sets. We check the analytical PSDs used in Bayestar and in PyCBC are the same.
* Discussed about downloading bayestar skymaps for offline events and some other possible alternatives for the sky features calculations.

### Action items:

* [x] Prepare features extracting and training scripts for review
* [x] Download bayestar skymaps with other authentication method, as Deep suggested.
* [x] Prepare testing scripts along with comparison with BLU.

## 4 June 2021

* Discussed previous action items.
* Discussed Training and CV scripts, along with features calculation scripts.
* Discussed ML 2.0.

### Action items:

* [x] Work on ML 2.0.
* [x] Add docstrings in src scripts.

## 11 June 2021

* Discussed ML with QTs performance with the test set.

### Action items:

* [x] add config file instead of hardcoding the paths.
* [x] add the path to this wiki page to home.
* [x] Get for the test set the corresponding, ML and BLU thresholds for a particular FPP, eg 1e-2.
* [x] Write the requirements file for running the scripts.
* [x] Pre-process and save injection parameters datasets to avoid specificity in the data generation scripts.
* [x] Clean the scripts, add references, docstrings wherever required.
* [x] Prepare a script for Bayestar to include arbitrary PSDs. Ask Deep for using create-psd.py
* [x] Get ML results with DenseNets trained with more data.

## 18 June 2021

* Discussed ML with skymaps, and combined ML for the test set.
* Also, discussed the procedure for getting FPP's for the real events.
* Discussed about the packaging of the codes/workflow.

### Action items:

* [x] Install new conda env and construct the requirements.txt file.
* [x] Investigate high FPP region for ML v/s BLU, discard high FPP in QT ROC plots.
* [x] Test ML with Densenets trained on Kaggle.

## 2 July 2021

* Discussed **O3a injections** with ML and BLU [notebook](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/notebooks/O3a_events/background_injections_ML_blu.ipynb)
* Discussed **O3a real events** with ML and BLU [notebook](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/scripts/O3a_events/real_events_ML_BLU_FPP_results.ipynb)
* Discussed O3a real events data download from GWOSC, bayestar, scripts, events selection and data preparation.

### Action items:

* [x] Investigate the three interesting quadrants of the BLU v/s ML FPP plot for O3a real events. The events selected with FPP<1e-2 from the BLU and ML individually.
* [x] Compare O3a injection set with the train/test injection parameters distributions.

## 22 July 2021

* First meeting with J.R. Cudell
* Discussed the first questions. [google doc](https://docs.google.com/document/d/1xcBC6f6GrvmRFmz6DX0ZjD_JkhqfN3qoBR1DBv_LvA8/edit?usp=sharing)
* Curriculum learning for the subthreshold events?

### Action items:

* [x] Think about testing ML with spinning binaries as a sanity check.

## 23 July 2021

* Installation instructions: [wiki](https://git.ligo.org/srashti.goyal/lensid/-/wikis/Installation-instructions)
* Recap and Discuss **O3a real events** with ML and BLU [notebook](https://git.ligo.org/srashti.goyal/strong-lensing-ml/-/blob/master/scripts/O3a_events/real_events_ML_BLU_FPP_results.ipynb)
* Discussed O3a real events data download from GWOSC, bayestar, scripts, events selection and data preparation.
* Discuss **ML and BLU FPPs for test set** [notebook](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/review/ML_blu_FPPs_inj_pars_investigate.ipynb)
* Discuss about training with O3a psd, optimising training size etc.

### Action items:

* [x] update scripts to use the package and update the table above.
* [x] statistics for the k1, k2, k3 sky features.
* [x] clean-up the current git repo.

## 06 August 2021

* We discussed the sky features statistics. JR suggested that it might be useful to put cut on k1,k3 before training XGBoost.
* Organisation of the git repositories and packaging stuff. A saparate repository for O3b/O3 events will be created and the current repository would be published as a strong lensing pipeline.
* Went through data download and preparation scripts for O3b/O3 events using gwpy and gracedb. Notebooks can be found [here](https://git.ligo.org/srashti.goyal/lensid-ml-o3/-/blob/master/data_download_preparation)
* We decided that for skymaps LAL> bayestar> subthreshold is the order of preference as per availability. Also we should eliminated cWB only events.

### Action items:

* [x] Clean repository, test installation, and send across and email.
* [x] Prepare O3 scripts for the real events and produce preliminary set of results.

## 13 August 2021

* JR Tested the installation and added fix an issue of cloning. The installation seems to work fine.
* We went through the preliminary results of O3 event pairs. Notebook [here](https://git.ligo.org/srashti.goyal/lensid-ml-o3/-/blob/master/O3_ML/ML_pred_O3.ipynb).
* JR suggested to have a name for the analysis: LENSID is the consensus.
* JR and Deep agrees for trying out for super-sub pairs the analysis with current ML first and then check the performance. Also adding the figure of BLU FPP v/s ML FPP in the appendix of O3b lensing paper, seems reasonable.
* We need not upload all the data to git, on CIT it can be checked off. JR suggested some GPU clusters on CIT for training of densenets.

### Action items:

* [x] Make new repo for real events analysis.
* [x] fix whitening procedure for simulated events.. investigate for real events too.
* [x] Present/Update the lensing group about the preliminary results.
* [x] Move the analysis to CIT cluster, where GPU is available and is not too busy.

## 20 August 2021

* We discussed about packaging of the pipeline, and the git issue which Deep created. [here](https://git.ligo.org/srashti.goyal/strong-lensing-ml/-/issues/1 "Code changes required").
* We also discussed about the preliminary results and deciding on threshold on FPP for getting the candidate pairs.

### Action items:

* [x] Investigate extreme events in the test set for the BLU & ML, by seeing their QTs and skymaps to understand the independent behaviour of ML & BLU.
* [x] Use entry points as mentioned [here](https://git.ligo.org/srashti.goyal/strong-lensing-ml/-/issues/1 "Code changes required").
* [x] Create new repo for the package and package data, and probably move this review page also over there.

## 24 & 27 August 2021

* Deep suggested to include unit test with the code.
* JR and Srashti discussed the events list for O3b lensing paper, seeing the [document](https://docs.google.com/spreadsheets/d/1rV-b2HE2mGxrxRl9-rdEunLsp9f5S5sMhD5EauI1-nE/edit?usp=sharing) prepared by Justin.
* The whitening procedure is fixed for injections, the low frequency cut(flow) in psd generation was the problem. Notebook [here](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/review/whitening_investigations.ipynb).
* We discussed the events which have low ML FPP but high BLU FPP and vice versa, for the test set, by seeing the qtransforms and bayestar + PE skymaps for them. Notebook [here](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/review/ML_blu_FPPs_inj_pars_investigate.ipynb)
* J.R. thinks that the pipeline is almost ready for the code review and sign-off can happen within a week or two.
* For super-sub analysis the code will not change hence we can just include it is the result review or keep it for later.

### Action items:

* [x] Prepare the pipeline to get the first set of results with the accepted event list. update event list.
* [x] Convert training/testing notebooks to scripts format wherever possible.

## 7 September 2021

* We discussed the data preparation process for real events and also which events would be finally selected based on O3b catalogue. Deep suggested to look for offline events to make sure that the info doesn't change.
* J.R and Deep agree that we can send out preliminary set of results with the existing machine and background injections, we have about <span dir="">\~</span>100 events with FPP<1e-2.
* Deep suggested to visually inspect the candidate pairs, based on their QTs and skymaps.

### Action items:

* [x] Organise and send the event list to Justin etc. as a preliminary set of results.
* [x] Write notebook to visually inspect the candidate real event pairs in O3.

## 14 September 2021

* We discussed about the pending tasks before the result review and decided to follow up via emails till the code review finishes.
* Deep and JR both suggested to converted all the neccesary codes into scripts format as diff would work properly with scripts instead of notebooks. Both also suggested to write config files for training and testing the ML models.

### Action items:

* [x] Write config files for train-test workflow.
* [x] Generate dataset from scratch on CIT.
* [x] Write a script and config for full ML predictions.
* [x] Update event list for O3 events and send to the lensing channel.

## 5 October 2021

* We discussed about the code review and the scripts.
* Deep and JR both suggested to have a condor dag submission routine for the overall workflow.
* We hope to have a sign-off in a week or two.
* Deep suggested to have a merge request to change the reviewed scripts.
* JR suggested to meet every week for efficient review.

### Action items:

* [x] Check off all the comments and issues in the review table.
* [x] Prepare injection set for super-sub pairs. Lensed and Unlensed.
* [x] Write scripts for submitting condor dags.

## 12 October 2021

* We discussed about the git issues that Deep created for data generation scripts.
* The condor scripts are ready and JR and Deep are fine with the train-test workflow and predictions for O3 scripts.
* From now on any changes to the code should go through a merge request.

### Action items:

* [x] Update code review page for the sign-offs of the updated scripts.

## 19 October 2021

* We the discussed the comments that Deep and JR had for the scripts.
* JR and Deep think that code can be signed off by next Tuesday.
* Deep and JR suggested to restrict the testing set to snr>8 events.

### Action items:

* [x] write scripts for data downloading of real events.

## 26 October 2021

* We the discussed the comments that Deep and JR had for the scripts.
* JR and Deep think that code can be signed off by next Tuesday.
* Srashti shall work towards result review.
* We discussed the sanity check of healpix cartesian projection( [hp_cartview.ipynb](https://git.ligo.org/srashti.goyal/lensid/-/blob/master/review/hp_cartview.ipynb) ).

### Action items:

* [x] simplify/optimise the learning rate scheduler in densenets training.
* [x] write script for systematic BLU calculation and plots for the O3 real events.
* [x] retrain densenets using whitened QTs, wider qrange etc.

* [x] Ask lensing group for the O3b representative psd.
* [x] It seems that the dimensions of Healpix grid for bayestar skymaps is same. Compare the overlap and other statistic with the current cartesian map method to the bayestar-skymap-flatten skymap method.
* [ ] Test robustness of ML with spinning binaries.

## 9 November 2021

* All the scripts for the code review are checked by Deep and JR.
* A minor changes in the new branch development is pushed.
* Deep won't be able to do with the result review due to the other commitments.
* JR suggested to meet at Wednesdays, 5 pm IST on google meets.
* We discussed about the remaining sanity checks, result review and the real noise injections.

### Action items:

* [x] Send the merge request with the development branch, highlighting the code review essential modified scripts.
* [x] Add a section for the Code review sign off and send across an email to the committee heads.
* [x] Create a google link for the future meetings, with JR.

## 17 November 2021

* Merge request approved by Deep and JR. Development branch merged.
* JR and Deep prepared the code review report, final code- review signoff is awaited.

### Action items:

* [x] Look into skymap calculations, theta to declination conversion as JR pointed out.
* [x] Wrap up the code review.

