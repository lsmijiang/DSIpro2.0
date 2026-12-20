# DSIpro User Manual V2.0

Mi Jiang · Central South University · Sun Yat-sen University

Last manual update: November 2021

![DSIpro Manual V2.0 cover](DSIpro_English_assets/cover-front.png)

## Table of Contents

- [I. Introduction to DSIpro](#i-introduction-to-dsipro)
- [References](#references)
- [II. Functional Description](#ii-functional-description)
  - [1. Input and Output](#1-input-and-output)
  - [2. Command Reference](#2-command-reference)
    - [2.1 Commands for SBAS/Stacking](#21-commands-for-sbasstacking)
    - [2.2 Commands for DSI](#22-commands-for-dsi)
- [III. Processing Examples](#iii-processing-examples)
  - [1. Example A](#1-example-a)
  - [2. Example B](#2-example-b)
- [IV. Changelog](#iv-changelog)

## I. Introduction to DSIpro

DSIpro is an open-source software package for interferometric synthetic aperture radar (InSAR) time-series analysis. It is suitable for monitoring surface deformation in low-coherence areas, such as vegetated terrain. It substantially improves the signal-to-noise ratio of interferometric signals and provides high-quality data for geoscience research.

DSIpro was developed from the first release of SHPS-InSAR. The author renamed the software to emphasize its focus on distributed scatterer interferometry processing. In addition to correcting the first release, DSIpro supports multilooked data, greatly accelerating data inspection and processing. The addition of time-series phase reconstruction (Phase Linking) also substantially improves computational efficiency and estimation accuracy compared with the first release.

Interferometric coherence is the central theme of DSIpro [1]. Building on statistical decision theory, estimation theory, and adjustment theory, it extends data processing to the non-Gaussian and complex domains [2]. Its theoretical framework therefore differs from existing approaches that emphasize phase filtering. From this perspective, DSIpro may enable deformation monitoring at full resolution. Analytical determination of the rejection region for homogeneous sample selection makes DSIpro nearly 200 times faster than conventional KS/AD algorithms [3].

DSIpro is open-source software developed in MATLAB and is compatible with both Linux and Windows. It has been tested with MATLAB R2016a, R2018b, R2020b, and R2021a.

## References

1. Jiang Mi, Ding Xiaoli, Li Zhiwei. Hybrid Approach for Unbiased Coherence Estimation for Multi-Temporal InSAR, IEEE Transactions on Geoscience and Remote Sensing, 52(5): 2459-2473, 2014
2. Jiang Mi, Monti-Guarnieri Andrea. Distributed Scatterer Interferometry with The Refinement of Spatiotemporal Coherence, IEEE Transactions on Geoscience and Remote Sensing, 58(6): 3977-3987, 2020
3. Jiang Mi, Ding Xiaoli, Hanssen Ramon, Malhotra Rakesh, Chang Ling. Fast statistically homogeneous pixel selection for covariance matrix estimation for multitemporal InSAR. IEEE Transactions on Geoscience and Remote Sensing, 53(3): 1213 - 1224, 2015

## II. Functional Description

DSIpro provides adaptively multilooked phase and (approximately) unbiased coherence observations for small baseline subset (SBAS) and Stacking techniques, supporting large-area surface deformation surveys. It also provides high-resolution time-series phase observations for distributed scatterer interferometry (DSI), supporting detailed deformation monitoring at local scales. In addition, DSIpro supports distributed scatterer selection, spatial network optimization, and speckle reduction. Figure 1 illustrates the software workflow, its main functions, and the corresponding user commands.

![Figure 1. DSIpro processing workflow, main functions, and commands](DSIpro_English_assets/image1.png)

**Figure 1. DSIpro processing workflow, main functions, and commands**

### 1. Input and Output

DSIpro uses the GAMMA software format as its default input format for intensity image stacks (real-valued) and differential interferogram stacks (complex-valued), with big-endian byte order. Users of SNAP, ISCE, and other software can preprocess their data according to the variable definitions in Table 1 and then import the data into DSIpro.

**Table 1. Definitions of input data variables**

| Input | Single-look | Multilook | Notes |
| --- | --- | --- | --- |
| Intensity | $\lvert s_i\rvert^2$ | $\sum_L\lvert s_i\rvert^2$ | $s_i$ denotes a single-look complex image. $L$ is the number of spatial samples (looks). |
| Differential interferogram | $\frac{s_1\cdot s_2^*\cdot e^{-j\phi_{12}}}{\lvert s_1\rvert\lvert s_2\rvert}$ | $\frac{\langle s_1\cdot s_2^*\rangle_L\cdot e^{-j\phi_{12}}}{\sqrt{\langle\lvert s_1\rvert^2\rangle_L\cdot\langle\lvert s_2\rvert^2\rangle_L}}$ | $\langle\rangle$ denotes spatial averaging, $*$ denotes complex conjugation, and $\phi_{12}$ denotes the topographic phase between images 1 and 2. |

The functions freadbkj and ImgRead import individual images and image stacks, respectively. To address memory constraints when processing large datasets, DSIpro is designed to load images into the workspace individually and write the results to local directories. See the parmslist_generator function for details.

DSIpro outputs MAT files and GAMMA-format binary files by default. To modify the results, use freadbkj or ImgRead to load the files into the workspace.

### 2. Command Reference

DSIpro consists of two modules designed for SBAS/Stacking and DSI, respectively. Users can also select functions from either module to suit their usual workflows.

#### 2.1 Commands for SBAS/Stacking

##### 1. Statistically Homogeneous Pixel Selection

```matlab
>> [SHP]=SHP_SelPoint(mlistack,CalWin,Alpha,EstAgr)
```

**Table 2. Statistically homogeneous pixel selection using SHP_SelPoint**

| Group | Parameter | Description |
| --- | --- | --- |
| Input | `mlistack` | SAR intensity image stack |
| Input | `CalWin` | Window size [azimuth, slant range] |
| Input | `Alpha` | Significance level of the hypothesis test |
| Input | `EstAgr` | Homogeneous sample selection method |
| Output | `SHP` | Structure containing the set of homogeneous samples, sample count, and window size |

The statistically homogeneous pixel (SHP) selection algorithm compares the SAR intensity time series of the central pixel with those of other pixels within a window. It identifies spatial samples with similar backscattering properties to satisfy the fundamental assumptions of identical distribution and stationarity required for statistical inference, enabling statistically meaningful subsequent parameter estimation. The window size CalWin depends on the SAR image resolution. The ratio of its azimuth and range dimensions should be as close as possible to the inverse ratio of the corresponding resolutions. DSIpro offers two SHP selection methods, the parametric FaSHPS algorithm and the nonparametric BWS test. FaSHPS is computationally efficient, consumes little memory, and has higher statistical power for small to medium numbers of images (&lt;100). As the number of images increases, the two methods approach the same statistical power.

> Note: SHP_SelPoint supports both single-look and multilooked SAR intensity datasets and is suitable for large-area homogeneous sample selection. If an L-look intensity stack is imported and K homogeneous samples are selected for each central pixel, this is equivalent to selecting L*K samples under single-look conditions. If a base image is available, use SHP_FootPrint to display the spatial distribution of homogeneous samples for any pixel. For multilooked input data (L~=1), only the BWS method is applicable.

##### 2. Adaptive Multilooking and Coherence Estimation

```matlab
>> [Coh,Ph]=AdpCohEst(mlistack,mlilist,infstack,inflist,SHP,BiasCorr)

```

**Table 3. Adaptive multilooking and coherence estimation using AdpCohEst**

| Group | Parameter | Description |
| --- | --- | --- |
| Input | `mlistack` | SAR intensity image stack |
| Input | `mlilist` | SAR intensity image names &lt;yyyymmdd&gt; |
| Input | `infstack` | Differential interferogram stack |
| Input | `inflist` | Differential interferogram names &lt;yyyymmdd yyyymmdd&gt; |
| Input | `SHP` | Structure containing the set of homogeneous samples, sample count, and window size |
| Input | `BiasCorr` | Coherence bias correction option |
| Output | `Coh` | Interferometric coherence (real-valued) |
| Output | `Ph` | Adaptively multilooked differential interferometric phase (real-valued) |

After homogeneous sample selection, use AdpCohEst to estimate the adaptively multilooked phase and interferometric coherence. Adaptive multilooking substantially reduces phase noise, but it can cause phase aliasing in areas with high phase gradients (e.g., near faults). In such cases, the window size used for homogeneous sample selection must be chosen carefully. Coherence estimation, by contrast, requires more samples to reduce estimator bias. Enable the BiasCorr option to obtain approximately unbiased coherence estimates. In areas with high phase gradients, a large window can violate interferometric signal stationarity and lead to an underestimation of coherence. In such cases, use fringe-rate estimation to remove the contribution of deformation-induced fringes before estimating coherence.

> Note: AdpCohEst supports both single-look and multilooked datasets with either single-reference or multiple-reference interferogram stacks, making it suitable for small baseline subset processing. If an L-look dataset is imported and K homogeneous samples are selected for each central pixel, the adaptive multilooking and coherence estimation are equivalent to using L*K samples under single-look conditions. The estimated phase and coherence thus retain the characteristics of the original signal, which helps ensure that subsequent processing satisfies the assumed statistical models. For example, coherence estimated directly from L-look data reflects the coherence of the already filtered phase and will therefore be substantially higher.

##### 3. Rapid Data Inspection

```matlab
>> [Coh,Ph] = BoxCohEst(mlistack,mlilist,infstack,inflist,CalWin)

```

**Table 4. Conventional multilooking and coherence estimation using BoxCohEst**

| Group | Parameter | Description |
| --- | --- | --- |
| Input | `mlistack` | SAR intensity image stack |
| Input | `mlilist` | SAR intensity image names &lt;yyyymmdd&gt; |
| Input | `infstack` | Differential interferogram stack |
| Input | `inflist` | Differential interferogram names &lt;yyyymmdd yyyymmdd&gt; |
| Input | `CalWin` | Window size [azimuth, slant range] |
| Output | `Coh` | Interferometric coherence (real-valued) |
| Output | `Ph` | Multilooked differential interferometric phase (real-valued) |

Like AdpCohEst, BoxCohEst estimates multilooked phase and coherence, but uses a regular window CalWin. MATLAB built-in functions allow rapid estimation, making it suitable for inspecting and selecting datasets. In comparison with the previous release, BoxCohEst replaces Gaussian-kernel averaging with conventional equal-weight averaging to ensure compatibility with the equal-weight averaging applied to multilooked data before import.

##### 4. Despeckling

```matlab
>> Mliimg=DeSpeckling(mlistack,SHP)
```

**Table 5. Despeckling using DeSpeckling**

| Group | Parameter | Description |
| --- | --- | --- |
| Input | `mlistack` | SAR intensity image stack |
| Input | `SHP` | Structure containing the set of homogeneous samples, sample count, and window size |
| Output | `Mliimg` | Filtered SAR intensity dataset |

DeSpeckling supports despeckling for both single-look and multilooked SAR intensity datasets. If the SHP structure is unavailable, DeSpeckling uses equal-weight averaging within a regular window. Use the mlishow function to inspect the filtered images.

#### 2.2 Commands for DSI

##### 1. DSIpro Parameter File

DSI is designed for deformation monitoring at high spatial resolution and accepts only single-look datasets as input. These datasets occupy considerable workspace memory and can cause out-of-memory errors. DSIpro provides a parameter file for DSI processing that allows segmented data loading and reduces memory consumption. The main user commands are parmslist_generator and readDSIpro.

```matlab
>> parmslist_generator(diffpath,mlipath,ImgParms)

```

**Table 6. DSIpro parameter file generator parmslist_generator**

| Group | Parameter | Description |
| --- | --- | --- |
| Input | `diff_path` | Absolute path to the single-look differential interferogram stack |
| Input | `mli_path` | Absolute path to the single-look SAR intensity image stack |
| Input | `Imgparams` | Reference image parameters |
| Input | … | … |
| Output | `param_list` | DSIpro parameter file |

The parmslist_generator function accepts 11 input parameters. The first three specify the locations of the differential interferogram and SAR intensity stacks and the geometric parameters of the reference image. The function writes the resulting param_list file to the current directory. GAMMA users can run readGAMMAparams to generate Imgparams.

If no input parameters or too few input parameters are supplied, parmslist_generator generates an empty param_list file by default. Users can open and manually edit param_list in the current directory. This also makes DSIpro accessible to users of SNAP, ISCE, and other software.

Use readDSIpro to load the generated param_list file into the workspace and examine the function and meaning of each parameter.

> Note: In addition to param_list, DSIpro requires a data_list file consisting of N rows and two columns in the format yyyymmdd yyyymmdd. The data_list file can be obtained from software such as GAMMA or StaMPS. Its entries must match the filenames of the differential interferogram stack in diff_path. Users can also run Example B to check the data_list format. Unlike SBAS, DSI requires a single-reference differential interferogram stack as input. All DSI-related commands write their outputs to the current directory.

##### 2. Statistically Homogeneous Pixel Selection

```matlab
>> SHP_SelPoint_v2
```

**Table 7. Statistically homogeneous pixel selection using SHP_SelPoint_v2**

| Group | Parameter | Description |
| --- | --- | --- |
| Input | `param_list` | DSIpro parameter file. Parameters read include the SAR intensity stack directory mli_path, image dimensions nlines and nwidths, SHP selection method shp_method, window size shp_calwin, and significance level shp_alpha. |
| Output | `shp.ft` | Set of homogeneous samples (binary) |
| Output | `shp.bro` | Homogeneous sample count (binary) |

SHP_SelPoint_v2 is the DSI counterpart to SHP_SelPoint described in Section 2.1. For SHP_SelPoint_v2, inputs and outputs are specified in param_list. Users can also define and save the relevant parameters in param_list before running SHP_SelPoint_v2.

##### 3. Time-Series Phase Optimization (Phase Linking)

The theoretical foundation of time-series phase optimization is maximum likelihood estimation under a multivariate circular complex Gaussian distribution, and the core algorithm is a time-series phase optimizer. To balance computational efficiency and estimation accuracy, DSIpro uses a likelihood estimation method based on spectral estimation theory. Compared with conventional adaptive spatial filtering, time-series phase optimization exploits the temporal dimension and incorporates information from all N(N-1)/2 interferometric pairs, thereby using the full set of available observations.

```matlab
>> PhaseLinking(datalistname)
```

**Table 8. Time-series phase optimization using PhaseLinking**

| Group | Parameter | Description |
| --- | --- | --- |
| Input | `param_list` | DSIpro parameter file. Parameters and files read include the differential interferogram stack directory diff_path, image dimensions nlines and nwidths, window size shp_calwin, homogeneous sample set file shp.ft, and the number of processing blocks pl_blksize. |
| Input | `datalistname` | data_list file |
| Output | `fullnetworkcoh.mat` | Mean coherence matrix for the interferogram stack (MAT) |
| Output | `pcoh.mat` | A posteriori coherence (MAT) |
| Output | `MASK.mat` | Mask file (MAT) |
| Output | `*.pl` | Optimized phase stack in the pl_path directory (binary) |

PhaseLinking is designed for large datasets, particularly to prevent memory exhaustion caused by very large shp.ft matrices. The pl_blksize parameter divides the entire dataset, including shp.ft, into blocks. Because DSIpro is designed specifically for distributed scatterers, it masks pixels that have no homogeneous samples (which may be persistent scatterers) and pixels whose input data are entirely zero. The resulting mask is written to the MASK file.

The variable pcoh is the a posteriori coherence, which measures the agreement between the optimized phase stack and the adaptively multilooked phase stack. Values closer to 1 indicate better agreement. The original coherence information for the interferometric pairs is stored in the fullnetworkcoh coherence matrix. The program writes the optimized interferograms individually to the PL directory within the current directory.

> Note: The pl files in the PL directory contain complex-valued data. Their magnitude represents the original coherence of each interferometric pair and their phase represents the optimized phase. Coherence estimation in this step does not use intensity weighting, both to reduce the computational burden and because homogeneous samples have similar backscattering coefficients.

##### 4. DS Candidate Selection and Network Construction

```matlab
>> DsC2Spat(datalistname)
```

**Table 9. DS selection and network construction using DsC2Spat**

| Group | Parameter | Description |
| --- | --- | --- |
| Input | `param_list` | DSIpro parameter file. Parameters and files read mainly include the optimized phase directory pl_path, image dimensions nlines and nwidths, azimuth pixel spacing az_spacing, ground-range pixel spacing gr_spacing, homogeneous sample count shp.bro and threshold pl_bro, a posteriori coherence pcoh and threshold pl_pcoh, sampling resolution apsp_pixsize, and maximum interpoint distance apsp_dist. |
| Input | `datalistname` | data_list file |
| Output | `ph.mat` | Optimized phase information for DS candidates (complex-valued, MAT) |
| Output | `ij.mat` | Radar-coordinate row and column indices of DS candidates (MAT) |

DSIpro uses a posteriori coherence and the number of homogeneous samples as criteria for selecting distributed scatterer (DS) candidates, discarding all points with fewer homogeneous samples than the threshold pl_bro. Persistent scatterers are therefore excluded from the DSIpro selection procedure. Users must identify persistent scatterer candidates separately using criteria such as the amplitude dispersion index.

To construct a network from DS candidates, DsC2Spat first reduces their density to lower the memory consumption associated with very large numbers of points. The sampling interval depends on SAR image resolution. For Sentinel-1 data, a sampling interval of 100-200 m is recommended. The point with the highest a posteriori coherence is retained in each sampling grid cell. After Delaunay triangulation, DsC2Spat uses a shortest-path algorithm to perform quality control on point pairs (edges), with edge weights determined by temporal coherence. The program ultimately outputs only the candidate time-series phases and corresponding radar coordinates (before subsampling). Users can modify the output variables if they wish to obtain the optimized network.

> Note: Network optimization can increase overall temporal coherence and modify phase-unwrapping performance and the ill-conditioning of the spatial design matrix. It does not guarantee better results in the subsequent solution. Optimization can avoid or reduce isolated subsets, which commonly arise from conventional thresholding. The resulting network topology depends on candidate coordinates, the edge optimization strategy, and the method used to model the edges.

## III. Processing Examples

### 1. Example A

The DSIpro folder contains two subdirectories, ML and SL, which contain multilook and single-look stacks of differential interferograms and SAR intensity images, respectively, preprocessed using GAMMA. The study area covers Enshi City and its surroundings in Hubei Province, China, including man-made structures and natural surfaces such as bare ground and vegetation. A total of 20 Sentinel-1 TOPS acquisitions from September 2019 to May 2020 are used in this example. The original image dimensions are 1000 × 2500 pixels.

Example A demonstrates adaptive multilooking, coherence estimation, and despeckling using single-look and multilook data, followed by a brief comparison and analysis of the results. To avoid repeating the same operations, this example focuses on multilook data processing. The complete workflow is provided in the example_A script.

```matlab
% Set the paths to the five-look dataset
>> curpath   = pwd;
>> mlipath   = [curpath,filesep,'ML',filesep,'MLI'];
>> diffpath  = [curpath,filesep,'ML',filesep,'DIFF'];

% Read the GAMMA par file and extract the number of image lines
>> tag_files = dir([mlipath,filesep, '*.par']);
>> fname     = [mlipath,filesep,tag_files(1).name];
>> nlines    = readparam('azimuth_lines',fname);

% Load the five-look intensity and differential interferogram stacks into the workspace
>> mlistack =ImgRead(mlipath,'mli',nlines,'float32');
>> intfstack =ImgRead(diffpath,'diff',nlines,'cpxfloat32');

% Set the processing parameters
>> CalWin = [11 11];
>> Alpha=0.05;
>> EstAgr='BWS';
>> [SHP_ml]=SHP_SelPoint(mlistack.datastack,CalWin,Alpha,EstAgr);
```

The SAR intensity images have been averaged over five looks in the slant-range direction (the effective number of looks is less than five), resulting in a spatial resolution of approximately 20 m × 20 m. A square window of 11 × 11 pixels is therefore used, equivalent to 11 × 55 pixels in single-look data. For multilook data, only the BWS test is supported for statistically homogeneous pixel (SHP) selection.

```matlab
% Adaptive multilooking and coherence estimation
>> Biascorr='y';%make bias correction
>> [UbCoh_ml,AdpPh_ml] = AdpCohEst(mlistack.datastack,mlistack.filename,intfstack.datastack,intfstack.filename,SHP_ml,Biascorr);
```

Set Biascorr to 'y' to reduce both the bias and the variance of the coherence estimate. AdpCohEst performs adaptive estimation on multilook data and outputs unbiased coherence and adaptively multilooked phase. If SHP_ml is unavailable, use BoxCohEst to estimate coherence and phase quickly.

```matlab
% Adaptive despeckling
>> ADPMli = DeSpeckling(mlistack.datastack,SHP_ml);
```

Use the same commands with the paths pointing to the SL folder to process the single-look dataset. The window dimensions specified by CalWin for SHP selection should be inversely proportional to the spatial resolution. For the original resolution of 20 m × 5 m, example_A uses a window size of [11 21] and the FaSHPS test.

**Workspace memory and SHP selection runtime**

| No. | Multilook variable | Memory (MiB) | No. | Single-look variable | Memory (MiB) |
| --- | --- | --- | --- | --- | --- |
| 1 | intfstack | 76.29 M | 1 | intfstack | 381.47 M |
| 2 | mlistack | 38.15 M | 2 | mlistack | 190.74 M |
| 3 | SHP_ml | 58.65 M | 3 | SHP_sl | 555.52 M |
| 4 | BoxCoh_ml | 38.15 M | 4 | BoxCoh_sl | 190.73 M |
| 5 | BoxPh_ml | 38.15 M | 5 | BoxPh_sl | 190.73 M |
| 6 | UbCoh_ml | 38.15 M | 6 | UbCoh_sl | 190.73 M |
| 7 | AdpPh_ml | 38.15 M | 7 | AdpPh_sl | 190.73 M |

- Multilook: SHP_SelPoint operation completed in 11 min(s).
- Single-look: SHP_SelPoint operation completed in 1 min(s).

The following conclusions can be drawn from the output above.

- The multilook input data and output variables occupy approximately 326 MiB of workspace memory, about one-sixth of the 1,891 MiB required for the single-look data. Multilook data can therefore substantially reduce memory consumption.

- Although the single-look data require about six times as much workspace memory and use a window approximately twice as large, FaSHPS performs SHP selection 11 times faster than the BWS test, demonstrating its computational efficiency.

For accuracy assessments, see the simcoh and simshp functions and the references. The following discussion is a brief analysis of coherence and despeckling results. A comparison of phase results is presented in Example B.

![Figure 2. Temporal mean coherence](DSIpro_English_assets/image9.png)

**Figure 2. Temporal mean coherence**

As shown in Figure 2, the coherence estimated using DSIpro in panels (b) and (d) exhibits a more accurate spatial distribution and less bias than the estimates produced using fixed windows in panels (a) and (c), as adopted by software such as GAMMA and SNAP. In particular, the highly coherent point scatterers around the center of the image contaminate the surrounding distributed scatterers when fixed windows are used. This creates an impression of high coherence across the area, reduces spatial resolution and increases estimation bias. The adaptive window preserves the resolution of point scatterers because they have very few SHPs. In areas of low coherence, the larger number of SHPs reduces the estimation bias. However, a comparison of panels (b) and (d) reveals that the estimated coherence in the center of the image is still higher for multilook data than for single-look data. In areas with complex textures, multilooking averages some heterogeneous pixels before SHP selection. When the parameters are subsequently estimated, these heterogeneous scatterers lose spatial resolution and contribute to greater estimation bias. This is the cost of multilooking.

```matlab
% Inspect the SHPs of reference pixel [643 250]
>> mlipath   = [curpath,filesep,'ML',filesep,'MLI'];
>> basemapname = 'mli_ave.bmp';
>> SHP_FootPrint([mlipath,filesep,basemapname],SHP_ml,[643,250]);
```

![Figure 3. Statistically homogeneous pixel selection for multilook data](DSIpro_English_assets/image10.png)

**Figure 3. Statistically homogeneous pixel selection for multilook data**

Figure 3 illustrates SHP selection at Enshi Xujiaping Airport. For the reference pixel marked in red, the [11 11] boxcar window includes surfaces with different backscattering characteristics, such as the runway and the surrounding bare ground. This violates the stationarity assumption. The selected samples do not belong to a common population and are therefore unsuitable for statistical inference.

Direct averaging of SAR intensities over statistically homogeneous pixels produces a despeckled intensity image (Figure 4), without the need for more complex statistical procedures such as the minimum-variance unbiased estimator in Lee filtering or the weighted averaging used in non-local filtering.

![Figure 4. Despeckling of single-look data](DSIpro_English_assets/image11.png)

**Figure 4. Despeckling of single-look data**

### 2. Example B

Example B demonstrates how to set up the parameter file, perform phase linking, select distributed scatterer (DS) candidates, and optimize the spatial network using single-look data. The results are briefly compared and analyzed. The procedures for SHP selection and coherence estimation described in Example A also apply here. See the example_B script for the complete workflow.

```matlab
% Specify the directories for the single-look, single-master data stacks
>> curpath   = pwd;
>> mlipath   = [curpath,filesep,'SL',filesep,'MLI'];
>> diffpath  = [curpath,filesep,'SL',filesep,'DIFF'];
% Read the GAMMA parameter file
>> tag_files = dir([mlipath,filesep, '*.par']);
>> fname      = [mlipath,filesep,tag_files(1).name];
>> ImgParms  = readGAMMAparams(fname);

% Generate the DSIpro parameter file, param_list
>> parmslist_generator(diffpath,mlipath,ImgParms);
```

The generated param_list file is saved in the current folder. The parameters are described below.

```matlab
%the details of param_list are given as follows,
%   lines:          lines of reference image
%   widths:         widths of reference image
%   rlks:           looks in range
%   azlks:          looks in azimuth
%   rg_spacing:    range pixel spacing [m]
%   az_spacing:    azimuth pixel spacing [m]
%   inc:            incidence angle [degree]
%
%   %source path
%   proc_path:     directory under process
%   diff_path:     directory including single-master differential interferogram series (complex)
%   mli_path:      directory including intensity SAR series
%   pl_path:       directory of optimal differential interferogram series (complex)
%
%   %processing parameters
%   pl_bro:       threshold of number of brother pixels [pixels]
%   pl_pcoh:      threshold of posteriori coherence
%   pl_blksize:    block size to process big image series
%   shp_calwin:    sliding window size [pixels]
%   shp_method:    method for homogeneous pixel selection
%   shp_alpha:     significance level of hypothesis test
%   apsp_pixsize:  resampling interval for spatial network construction [m]
%   apsp_dist:     maximum distance between two spatial pixels [m]
```

parmslist_generator provides default parameter values. Users can modify any parameter manually or programmatically. For example, the default window size for SHP selection is [15 15], which is set to [11 21] for this example.

```matlab
>> SHP_SelPoint_v2;
% Specify the list of single-look differential interferogram names
>> datalistname = 'data_list';

% Perform phase linking
>> PhaseLinking(datalistname);
```

For large datasets such as Sentinel-1, available memory may be insufficient to load the shp.ft file produced by SHP_SelPoint_v2. By default, DSIpro divides the entire dataset into three blocks for phase linking and then combines the processed blocks. For small datasets, the number of blocks can be set to the minimum value of 1.

```matlab
% Select DS candidates and optimize the network
>> DsC2Spat(datalistname);
```

In this example, pixels with fewer than pl_bro = 20 statistically homogeneous pixels are excluded, and those with posterior coherence of at least pl_pcoh = 0.75 are retained from the phase-linked data. A sampling interval of 100 m is used to reduce the density of DS candidates.

![Figure 5. Dataset quality assessment](DSIpro_English_assets/figure5.png)

**Figure 5. Dataset quality assessment**

Figures 2 and 5 indicate that the overall dataset quality is moderate. The spatial distribution of posterior coherence shows that certain natural surfaces and impervious surfaces can maintain coherence. The coherence matrix indicates that the mean coherence of every interferometric pair exceeds approximately 0.22, with particularly good interferometric quality for acquisitions numbered 8 through 16.

Figure 6 compares different phase estimates with the original differential interferometric phase. In highly coherent areas, all methods preserve spatial phase continuity. However, the method in panel (b) cannot preserve spatial resolution, especially the phase values of point scatterers near the center of the image. In areas of low coherence, spatial averaging alone cannot improve the signal-to-noise ratio in noisy regions. Consequently, the estimates in panels (b) and (c) contain spurious signals with abrupt spatial phase jumps and lack continuity. By exploiting information in the temporal dimension, phase linking in panel (d) recovers some of the signal from noisy regions and produces a more spatially continuous phase.

![Figure 6. Comparison of differential interferograms. (a) Original phase, (b) fixed-window multilooking, (c) adaptive multilooking, and (d) phase linking.](DSIpro_English_assets/figure6.png)

**Figure 6. Comparison of differential interferograms. (a) Original phase, (b) fixed-window multilooking, (c) adaptive multilooking, and (d) phase linking.**

![Figure 7. Comparison of the spatial network before and after optimization](DSIpro_English_assets/figure7.png)

**Figure 7. Comparison of the spatial network before and after optimization**

Figure 7 shows the results of spatial network optimization using the shortest-path algorithm. The network in panel (b) has a higher edge density and higher temporal coherence (Figure 8), indicating improved network quality, and contains no isolated subsets. However, the network geometry also changes, affecting the number of closed triangles available for phase unwrapping and the structure of the design matrix. These effects may be beneficial or detrimental depending on the case.

![Figure 8. Comparison of temporal coherence histograms before and after spatial network optimization](DSIpro_English_assets/image20.png)

**Figure 8. Comparison of temporal coherence histograms before and after spatial network optimization**

## IV. Changelog

Version V2.0 (Chinese and English editions) | Updated 2021-11-27

- Renamed the SHPS-InSAR software to DSIpro.

- Merged AdpCohEst with BiasCorr and simshp with GLRT_CR. Removed the BiasCorr, BiasCorrAcc, GLRT_CR, and GLRT_SelPoint functions.

- Added support for multilook datasets, including coherence estimation, adaptive multilooking, and despeckling.

- Replaced the Gaussian kernels in the BoxCohEst and DeSpeckling functions with uniform averaging.

- Added the DSI module, including phase linking and network optimization.

- Added a parameter file generator and revised the input and output methods.

## Contact

SGES, Sun Yat-sen University

Mi Jiang

- [jiangmi@csu.edu.cn](mailto:jiangmi@csu.edu.cn)
- [jiangmi@mail.sysu.edu.cn](mailto:jiangmi@mail.sysu.edu.cn)

- [SGES website](http://sges.sysu.edu.cn)

[Back cover](DSIpro_English_assets/cover-back.png)
