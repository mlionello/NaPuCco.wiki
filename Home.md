Welcome to the NaPuCco wiki!

### Step 1: Generating volumes <a name="genvol"/>
Volumes carrying effected and non-effected voxels can be generated calling generate_volumes. Fo

  - **generate_volumes(nb_subjects, nb_features, nb_timepoints, nb_outfeat, r2_target)_**: it will generate nb_subjects volumes with nb_features regressors and nb_timepoints timepoints. the volume is composed by nb_outfeat voxels. For each volume, a R2 target effect for all its voxel is sampled from $\mathcal{N}$(r2mu, r2std) when **r2_target=[r2mu, r2std]**. [DEPRECATED: If r2_target is given empty, volumes will be still considered as effected but composed by voxels non-effected; see below to build non-effected volumes.]
  
  - **generate_volumes(nb_subjects, nb_features, nb_timepoints, nb_outfeat, r2_target, [] 'greater_dist', 1)_** with a large **nb_subjects**>400 when **greater_dist** is set to 1
  the volumes will be generated to fit a broad distribution of R2. By doing in this way, it will not be necessary to generate different set of volumes to investigate different different R2. The distribution is given in the function **getR2_fromdist()** inside *generators/create_subject.m_
  
  - By default the variability of the R2 in each volume is given by the variability passed by the parameter **_vc_correction(..., 'threshold', 0.002)_**.
  Variance within each volume can be controlled via **_vc_correction(..., 'vox_variability', 0)_**.
  
  - **generate_volumes(nb_subjects, nb_features, nb_timepoints, 0, [], 'nb_noneff_voxel', nb_outfeat)_** in this case the volume will be composed by 0 effected voxels and nb_outfeat of non-effected voxels (voxels not carrying effects). The generated volume will be stored in _subj_XXX.m_ file in the variable datanull.
  
  - **generate_volumes(nb_subjects, nb_features, nb_timepoints, nb_outfeat_eff, r2_target, 'nb_noneff_voxel', nb_outfeat_noneff)_** will generate nb_subjects volumes files , _subj_{1...nb_subjects}.m_, containing both variable _data_ and _datanull_
  
  - **generate_volumes(... 'numb_permutations', 2000)_** it will generate 2000 timepoints shuffling synchronized with the other volumes and other voxels within the same generation. The shuffling schema is stored in _hyparams.mat_ file

**IF GENERATION IS EARLY INTERRUPTED** it can be resumed via **_resume_generation(path)_**

### Step 2: Simulating Experiments <a name="simexp"/>
The results of each experiment include whether it passed the alpha level threshold for both Voxelwise and Clusterbased corrections:
  
  - **_subj_subsampling(correction, homepath, nb_subj, nb_rep, r2)_** It applies the given **correction** to **nb_subj** combined subjects randomly sampled from **homepath** and it repeats the extraction and the correction **nb_rep** times. The results (pass or fail) are saved in _grouping_ folder. If **r2** dist is not empty, such as **r2=[r2_mean, r2_std]**, effected volumes are sampled in order to match the distribution $\mathcal{N}$(**r2_mean, r2_std**).
  
  - **_subj_subsampling(..., 'fpr', 0)_** it computes only the power. In the case that the non effected volumes are computed separately from the effected ones, **NONEFFFOLD** is needed where taking the non effected samples from.
  **_subj_subsampling(..., 'power', 0)_** it computes only the fpr. *homepath* is assumed to list the paths to effected and non-effected volumes.

 - **_subj_subsampling(...,  'subj_range' = [5: 5: nb_subj])_** the output will match the combinations of subjects grouped according to the given interval.

 - **_subj_subsampling(...,  'vx_rangeII', [500:500:10000])_** The experiments will be repeated while varying the size of non-effected volumes (this is a mandatory step to identify the number of non-effected voxels needed for statistics to converge). In the cluster-based correction case, the size of non effected volumes will be determined by the size of effected volumes and calcualted in _utils/resizecubicpadding.m_

 - **_subj_subsampling(...,  'vx_range',  [3:1:10])_** (Power estimation for lusterbased case) The experimetns will be repeated while varying the size of the effected volumes.

  - **_subj_subsampling(..., 'stack_mem', 600)_** When iterating the volumes sampling, up to 600 volumes are kept (based on a ranking queue with respect their usage) in the RAM for the sampling process without need to reload them at every repetition of the experiment.

  - **_compute_mean_res(path)_** it generates the average results for all the experiments simulated by **subj_subsampling**. path must in the format 'data/inXX_tXX/results/XXXXX/grouping'.

**IF EXPERIMENT IS EARLY INTERRUPTED** it can be resumed via **_subj_subsampling(..., 'resfolder', path)_** while keeping the other arguemnts explictly identical to the other experiment repetitions. path must in the format 'data/inXXX_tXXXX/results/XXXXXX'.