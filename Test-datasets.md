# Kiln test datasets

## 1. Developmental biology — multichannel and time series

- **Zebrahub ZMNS002 — zebrafish embryo**
  Two-channel light-sheet imaging: labelled nuclei and mezzo; 225 timepoints.
  Coverage: primary multichannel time-series showcase.
  [Open in Kiln][zmns002] · [Reference / data](https://public.czbiohub.org/royerlab/zebrahub/imaging/multi-view/ZMNS002.ome.zarr)

- **Zebrahub ZSNS001 — zebrafish embryo**
  Single-channel light-sheet imaging with labelled nuclei; 791 timepoints.
  Coverage: large single-channel volumes and long time-series navigation.
  [Open in Kiln][zsns001] · [Reference / data](https://public.czbiohub.org/royerlab/zebrahub/imaging/single-objective/ZSNS001.ome.zarr)

- **HeLa mitosis — cell division**
  Three channels, two active; 40 timepoints; small volume.
  Coverage: quick multichannel and time-series sanity check.
  [Open in Kiln][hela] · [Reference / data: IDR0052](https://uk1s3.embassy.ebi.ac.uk/idr/zarr/v0.4/idr0052A/5514375.zarr)

- **Fibroblast — four-channel time series**
  Four-channel fibroblast imaging, opened at timepoint 9.
  Coverage: four-channel composition, time switching and thin volumes.
  [Open in Kiln][fibroblast] · [Reference / hosted data: IDR0101](https://d39zu0xtgv0613.cloudfront.net/multichannel/13457227.zarr/13457227.zarr)

## 2. Cryo-electron tomography — segmentation layers

- **Chlamydomonas — four annotation layers**
  Tomogram with membrane, ribosome, mitochondrion and thylakoid segmentations.
  Coverage: multiple label layers, visibility, colouring and volume/label composition.
  [Open in Kiln][chlamy] · [Reference: CryoET Data Portal, 10302](https://cryoetdataportal.czscience.com/datasets/10302)

## 3. Neuroscience and medical imaging

- **Brainbow mouse brain — ChroMS**
  Large static, three-channel mouse brain volume.
  Coverage: multichannel streaming and large-volume memory pressure; also a stress test.
  [Open in Kiln][brainbow] · [Reference / data: IDR0048](https://uk1s3.embassy.ebi.ac.uk/idr/zarr/v0.4/idr0048A/9846151.zarr/0)

- **Neocortical axons — sparse neuroscience**
  Mouse cortical axons; 1464 × 1033 × 76 voxels (XYZ), uint8.
  Coverage: thin structures, anisotropic spacing and flat-volume LOD. All four pyramid levels preserve Z.
  [Open in Kiln][axons] · [Reference: Open SciVis](https://github.com/InsightSoftwareConsortium/OMEZarrOpenSciVisDatasets#neocortical_layer_1_axons)

- **Brain ventricles — medical MRI**
  Human head MRI highlighting cerebrospinal-fluid cavities; 256 × 256 × 124 voxels (XYZ), uint8.
  Coverage: quad view, orthogonal slices, windowing and XY-only downsampling.
  [Open in Kiln][mri] · [Reference: Open SciVis](https://github.com/InsightSoftwareConsortium/OMEZarrOpenSciVisDatasets#mri_ventricles)

## 4. Engineering — CT and defect inspection

- **Engine block — engineering CT**
  CT of two engine cylinders; 256 × 256 × 128 voxels (XYZ), uint8.
  Coverage: hard surfaces, cavities, orthographic projection and isosurface thresholds.
  [Open in Kiln][engine] · [Reference: Open SciVis](https://github.com/InsightSoftwareConsortium/OMEZarrOpenSciVisDatasets#engine)

- **Defective truss — industrial inspection**
  Simulated CT of a lattice with five manufacturing defects; 1200³ voxels, float32.
  Coverage: thin struts, small defects, isosurfaces, LOD transitions and close-up inspection.
  [Open in Kiln][truss] · [Reference: Open SciVis](https://github.com/InsightSoftwareConsortium/OMEZarrOpenSciVisDatasets#synthetic_truss_with_five_defects)

## 5. Physics — combustion, fluids and scalar fields

These stores contain individual snapshots, not animated simulations.

- **Heptane combustion**
  Burning heptane jet; 302³ voxels, uint8.
  Coverage: translucent DVR, transfer functions and irregular volume boundaries.
  [Open in Kiln][heptane] · [Reference: Open SciVis](https://github.com/InsightSoftwareConsortium/OMEZarrOpenSciVisDatasets#csafe_heptane)

- **Miranda — fluid mixing**
  Rayleigh–Taylor instability density field; 1024³ voxels, float32.
  Coverage: floating-point normalization, dense-volume rendering, LOD refinement and cache pressure.
  [Open in Kiln][miranda] · [Reference: Open SciVis](https://github.com/InsightSoftwareConsortium/OMEZarrOpenSciVisDatasets#miranda)

- **Magnetic reconnection — plasma physics**
  Magnetic-reconnection simulation snapshot; 512³ voxels, float32.
  Coverage: continuous scalar fields, floating-point windowing and transfer functions.
  [Open in Kiln][magnetic] · [Reference: Open SciVis](https://github.com/InsightSoftwareConsortium/OMEZarrOpenSciVisDatasets#magnetic_reconnection)

- **Hydrogen atom — quantum physics**
  Electron probability distribution in a strong magnetic field; 128³ voxels, uint8.
  Coverage: small single-resolution volumes and translucent structures.
  [Open in Kiln][hydrogen] · [Reference: Open SciVis](https://github.com/InsightSoftwareConsortium/OMEZarrOpenSciVisDatasets#hydrogen_atom)

## 6. Dedicated regression and stress tests

These remain useful even where their visual subject overlaps with the main examples.

- **Zebrahub ZMNS001 — chunks spanning timepoints**
  Two-channel zebrafish development; 270 timepoints.
  Coverage: coarsest chunks contain two timepoints, testing time indexing within chunks.
  [Open in Kiln][zmns001] · [Reference / data](https://public.czbiohub.org/royerlab/zebrahub/imaging/multi-view/ZMNS001.ome.zarr)

- **Mouse fibroblast TE10 — closely spaced membranes**
  Ground-truth mitochondrial inner/outer membrane and endoplasmic reticulum segmentations.
  Coverage: label alignment, closely spaced surfaces and occlusion.
  [Open in Kiln][te10] · [Reference: CryoET Data Portal, 10010](https://cryoetdataportal.czscience.com/datasets/10010)

- **McDole mouse embryo — streaming stress test**
  Whole-embryo light-sheet imaging; two channels and 532 timepoints.
  Coverage: large multichannel time series with plane-shaped chunks and high request counts.
  [Open in Kiln][mouse] · [Reference / data: IDR0044](https://uk1s3.embassy.ebi.ac.uk/idr/zarr/v0.4/idr0044A/4007801.zarr)

- **Marschner–Lobb — sampling diagnostic**
  Synthetic high-frequency scalar field; 41³ voxels, uint8, one resolution level.
  Coverage: interpolation, sampling artifacts, ray-step sensitivity and volumes smaller than a standard brick.
  [Open in Kiln][marschner] · [Reference: Open SciVis](https://github.com/InsightSoftwareConsortium/OMEZarrOpenSciVisDatasets#marschner_lobb)

## 7. Coverage still to add

- XYZ-ordered spatial axes.
- More than four source channels, selecting different subsets for display.
- A labelled dataset with many individually selectable segment IDs.
- Matched data in different storage layouts for controlled streaming comparisons.

[zmns002]: https://kilnrender.com/app/multichannel/?dataset=https%3A%2F%2Fpublic.czbiohub.org%2Froyerlab%2Fzebrahub%2Fimaging%2Fmulti-view%2FZMNS002.ome.zarr&mode=mip&up=-y&timepoint=120&channels=0%2C255%2C0%2C1.0%2C1%2C0.0%2C0.03%3B255%2C0%2C255%2C1.0%2C1%2C0.0%2C0.03
[zsns001]: https://kilnrender.com/app/?dataset=https%3A%2F%2Fpublic.czbiohub.org%2Froyerlab%2Fzebrahub%2Fimaging%2Fsingle-objective%2FZSNS001.ome.zarr&mode=mip&up=-y&tf=hot&timepoint=400
[hela]: https://kilnrender.com/app/multichannel/?dataset=https%3A%2F%2Fuk1s3.embassy.ebi.ac.uk%2Fidr%2Fzarr%2Fv0.4%2Fidr0052A%2F5514375.zarr&mode=mip&up=-y&timepoint=20
[fibroblast]: https://kilnrender.com/app/multichannel/?dataset=https%3A%2F%2Fd39zu0xtgv0613.cloudfront.net%2Fmultichannel%2F13457227.zarr%2F13457227.zarr&up=-y&mode=mip&scale=0.50&cam=-0.430%2C3.140%2C1.276%2C-0.001%2C0.048%2C0.022&channels=0%2C0%2C255%2C1.00%2C1%2C0.00%2C0.01%3B255%2C255%2C0%2C1.00%2C1%2C0.00%2C0.01%3B255%2C0%2C0%2C1.00%2C1%2C0.00%2C0.01%3B255%2C255%2C255%2C1.00%2C1%2C0.00%2C0.02&slice=1024%2C1024%2C18%2C1%2C1%2C1&timepoint=9
[chlamy]: https://kilnrender.com/preview/feat-labels-ui/app/?dataset=https%3A%2F%2Ffiles.cryoetdataportal.cziscience.com%2F10302%2F20230904_chlamy_BrnoKrios_Xe_WebUI_pretilt10_step2_Position_54%2FReconstructions%2FVoxelSpacing7.840%2FTomograms%2F100%2F20230904_chlamy_BrnoKrios_Xe_WebUI_pretilt10_step2_Position_54.zarr&mode=dvr&labels=https%253A%252F%252Ffiles.cryoetdataportal.cziscience.com%252F10302%252F20230904_chlamy_BrnoKrios_Xe_WebUI_pretilt10_step2_Position_54%252FReconstructions%252FVoxelSpacing7.840%252FAnnotations%252F102%252Fmembrane-1.0_segmentationmask.zarr%2Chttps%253A%252F%252Ffiles.cryoetdataportal.cziscience.com%252F10302%252F20230904_chlamy_BrnoKrios_Xe_WebUI_pretilt10_step2_Position_54%252FReconstructions%252FVoxelSpacing7.840%252FAnnotations%252F101%252Fribosome-1.0_segmentationmask.zarr%2Chttps%253A%252F%252Ffiles.cryoetdataportal.cziscience.com%252F10302%252F20230904_chlamy_BrnoKrios_Xe_WebUI_pretilt10_step2_Position_54%252FReconstructions%252FVoxelSpacing7.840%252FAnnotations%252F116%252Fmitochondrion-1.0_segmentationmask.zarr%2Chttps%253A%252F%252Ffiles.cryoetdataportal.cziscience.com%252F10302%252F20230904_chlamy_BrnoKrios_Xe_WebUI_pretilt10_step2_Position_54%252FReconstructions%252FVoxelSpacing7.840%252FAnnotations%252F112%252Fthylakoid-1.0_segmentationmask.zarr
[brainbow]: https://kilnrender.com/app/multichannel/?dataset=https%3A%2F%2Fuk1s3.embassy.ebi.ac.uk%2Fidr%2Fzarr%2Fv0.4%2Fidr0048A%2F9846151.zarr%2F0&mode=mip&up=-y
[axons]: https://kilnrender.com/app/?dataset=https%3A%2F%2Fome-zarr-scivis.s3.us-east-1.amazonaws.com%2Fv0.5%2F96x2%2Fneocortical_layer_1_axons.ome.zarr&mode=mip&tf=hot
[mri]: https://kilnrender.com/app/?dataset=https%3A%2F%2Fome-zarr-scivis.s3.us-east-1.amazonaws.com%2Fv0.5%2F96x2%2Fmri_ventricles.ome.zarr&mode=dvr&tf=grayscale&layout=quad&proj=ortho
[engine]: https://kilnrender.com/app/?dataset=https%3A%2F%2Fome-zarr-scivis.s3.us-east-1.amazonaws.com%2Fv0.5%2F96x2%2Fengine.ome.zarr&mode=iso&iso=0.3&proj=ortho
[truss]: https://kilnrender.com/app/?dataset=https%3A%2F%2Fome-zarr-scivis.s3.us-east-1.amazonaws.com%2Fv0.5%2F96x2%2Fsynthetic_truss_with_five_defects.ome.zarr&mode=iso&iso=0.5
[heptane]: https://kilnrender.com/app/?dataset=https%3A%2F%2Fome-zarr-scivis.s3.us-east-1.amazonaws.com%2Fv0.5%2F96x2%2Fcsafe_heptane.ome.zarr&mode=dvr&tf=hot
[miranda]: https://kilnrender.com/app/?dataset=https%3A%2F%2Fome-zarr-scivis.s3.us-east-1.amazonaws.com%2Fv0.5%2F96x2%2Fmiranda.ome.zarr&mode=dvr&tf=coolwarm
[magnetic]: https://kilnrender.com/app/?dataset=https%3A%2F%2Fome-zarr-scivis.s3.us-east-1.amazonaws.com%2Fv0.5%2F96x2%2Fmagnetic_reconnection.ome.zarr&mode=dvr&tf=plasma
[hydrogen]: https://kilnrender.com/app/?dataset=https%3A%2F%2Fome-zarr-scivis.s3.us-east-1.amazonaws.com%2Fv0.5%2F96x2%2Fhydrogen_atom.ome.zarr&mode=dvr&tf=plasma
[zmns001]: https://kilnrender.com/app/multichannel/?dataset=https%3A%2F%2Fpublic.czbiohub.org%2Froyerlab%2Fzebrahub%2Fimaging%2Fmulti-view%2FZMNS001.ome.zarr&mode=mip&up=-y&timepoint=150&channels=0%2C255%2C0%2C1.0%2C1%2C0.0%2C0.03%3B255%2C0%2C255%2C1.0%2C1%2C0.0%2C0.03
[te10]: https://kilnrender.com/preview/feat-labels-ui/app/?dataset=https%3A%2F%2Ffiles.cryoetdataportal.cziscience.com%2F10010%2FTE10%2FReconstructions%2FVoxelSpacing13.400%2FTomograms%2F100%2FTE10.zarr&mode=dvr&labels=https%253A%252F%252Ffiles.cryoetdataportal.cziscience.com%252F10010%252FTE10%252FReconstructions%252FVoxelSpacing13.400%252FAnnotations%252F101%252Fmitochondrial_inner_membrane-1.0_segmentationmask.zarr%2Chttps%253A%252F%252Ffiles.cryoetdataportal.cziscience.com%252F10010%252FTE10%252FReconstructions%252FVoxelSpacing13.400%252FAnnotations%252F100%252Fmitochondrial_outer_membrane-1.0_segmentationmask.zarr%2Chttps%253A%252F%252Ffiles.cryoetdataportal.cziscience.com%252F10010%252FTE10%252FReconstructions%252FVoxelSpacing13.400%252FAnnotations%252F102%252Fendoplasmic_reticulum_membrane-1.0_segmentationmask.zarr
[mouse]: https://kilnrender.com/app/multichannel/?dataset=https%3A%2F%2Fuk1s3.embassy.ebi.ac.uk%2Fidr%2Fzarr%2Fv0.4%2Fidr0044A%2F4007801.zarr&mode=mip&up=-y&timepoint=300&channels=0%2C255%2C0%2C1.0%2C1%2C0.0%2C0.017%3B255%2C0%2C255%2C1.0%2C1%2C0.0%2C0.007
[marschner]: https://kilnrender.com/app/?dataset=https%3A%2F%2Fome-zarr-scivis.s3.us-east-1.amazonaws.com%2Fv0.5%2F96x2%2Fmarschner_lobb.ome.zarr&mode=iso&iso=0.5
[tail]: https://kilnrender.com/app/?dataset=https%3A%2F%2Fpublic.czbiohub.org%2Froyerlab%2Fzebrahub%2Fimaging%2Fsingle-objective%2FZSNS001_tail.ome.zarr&mode=mip&up=-y&tf=hot&timepoint=400
[tailbud]: https://kilnrender.com/app/?dataset=https%3A%2F%2Fuk1s3.embassy.ebi.ac.uk%2Fidr%2Fzarr%2Fv0.3%2Fidr0051A%2F4007817.zarr&mode=mip&up=-y&tf=hot&timepoint=40
[blastocyst]: https://kilnrender.com/app/multichannel/?dataset=https%3A%2F%2Fuk1s3.embassy.ebi.ac.uk%2Fidr%2Fzarr%2Fv0.4%2Fidr0062A%2F6001240.zarr&mode=mip&up=-y