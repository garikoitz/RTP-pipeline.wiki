# What is manifest.json

The manifest.json file tells Flywheel what to expect from this Docker container, what inputs should it take, and how to construct the web client gui to be able to edit the configuration parameters. This is an example of how to set an input file in the manifest.json file:
```
"anatomical": {
      "description": "OPTIONAL: Anatomical (e.g., t1-weighted) NIfTI file. During the initial phase of processing, the diffusion data (b=0 images) will be aligned to this image. By default, the DWI data will be aligned to the MNI_EPI template.",
      "base": "file", "optional": true,
      "type": {"enum": ["nifti"]}},
```

And this is an example of how to set up a config parameter:
```
   "eddyCorrect": {
      "description": "DTIINIT: Motion and eddy-current correction. Options 0, 1, -1. 0=Only motion correction is done. 1=Do eddy-current and motion correction. -1=No motion or eddy correction. DEFAULT=-1",
      "default": -1,
      "type": "integer"
    },
```
