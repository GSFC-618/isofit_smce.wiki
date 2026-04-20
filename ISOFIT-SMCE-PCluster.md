Install directory `/shared-ebs/software/isofit`

module load singularity/4.3.4 <br>

singularity build --sandbox isofit_v3.7.5 docker://serbinsh/isofit_smce:multiarch_v3.7.5

singularity build --sandbox isofit_v3.7.5 isofit_v3.7.5.sif




<br>
<br>


singularity build isofit_v3.7.5.sif docker://serbinsh/isofit_smce:multiarch_v3.7.5

singularity shell --no-home --writable-tmpfs /shared-ebs/software/isofit/isofit_v3.7.5.sif

singularity exec --no-home --writable-tmpfs /shared-ebs/software/isofit/isofit_v3.7.5.sif /bin/bash


singularity run --no-home --writable-tmpfs /shared-ebs/software/isofit/isofit_v3.7.5.sif isofit --version




Setting up ISOFIT for use with Singularity
singularity run --no-home --writable-tmpfs /shared-ebs/software/isofit/isofit_v3.7.5.sif isofit download --help