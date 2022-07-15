# Setting up the pipeline(tested on CIT & ALICE@ICTS):-

1. initialise git-lfs : `git lfs install`

2. clone the git repo: `git clone https://git.ligo.org/srashti.goyal/lensid.git`

3. source a conda environment: `source /cvmfs/oasis.opensciencegrid.org/ligo/sw/conda/etc/profile.d/conda.sh;conda activate igwn-py37`

4. install package: `cd lensid/package ; pip install . ` Add `--user` flag if using clusterwide igwn-py37.

5. add path to scripts(in terminal or \~/.bashrc): `export PATH=$HOME/.local/bin:$PATH`

**Note: the --user flags are used as we are sourcing a cluster wide anaconda environment, if you have personal igwn-py37 copy, you can ignore that and also steps 3 & 5 and just activate your environment.**


**lalsuite-extra is required for generating bayestar skymaps.** The `LAL_DATA_PATH` should also be set in .bashrc.  More details: [here](https://lscsoft.docs.ligo.org/ligo.skymap/quickstart/install.html)

6. Test installation: `lensid_get_features_qts_ml --help` (ignore cuda library warnings.)

### Options for exporting `LAL_DATA_PATH` :-

- CIT : `export LAL_DATA_PATH=/home/srashti.goyal/.local/share/lalsimulation`

- Alice: `export LAL_DATA_PATH=/home1/srashti.goyal/py36_srashti/local/lalsimulation/share/lalsimulation`