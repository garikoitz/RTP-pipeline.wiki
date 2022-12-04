# Installation Procedure

There are four ways to run (and hence install) RTP-pipeline:

## Docker
```
docker pull garikoitz/rtp-pipeline:<version>
```

## Singularity
```
singularity rtp-pipeline_<version>.sif docker://garikoitz/rtp-pipeline:<version>
```
For Docker and Singularity, to know the latest version, check our [Docker Hub](https://registry.hub.docker.com/u/garikoitz)
## As part of the Flywheel platform
* Requires a paid Flywheel account, usually provided by your institution.
* If not available in the drop-down analysis gear list, ask your administration to install it.

## Directly within Matlab
Everything inside the containers can be run natively. This means that you will need to have all the software that we install in the container installed in your machine (for example MRtrix, ANTs, Python or Matlab). Once you do that, you can:
* Git clone the repositories, prepare the input data and config files and run the RTP() function.
* WE DON'T RECOMMEND THIS PATH. There are other dependencies that we control on the Docker containers that can't be controlled. The libraries will be different, different version in all softwares...
* This should only be used for development and testing purposes. If you want to contribute to the tool by fixing bugs or adding functionalities please let us know and we will help setting it up.
