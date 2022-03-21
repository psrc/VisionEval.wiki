This is an initial implementation of VisionEval for the Puget Sound region. The scripts in this repository are used to generate local data required to the VE-RSPM model within VisionEval. It includes standard inputs required to run this model, as well as updates to deeper data such as PUMS and household survey data used for underlying model estimation.

# Standard Usage 
This repository is currently only to be used a supplement to a standard VisionEval code base or install. To run with PSRC data, install/download VisionEval code and replace the `inputs` and `defs` data with those provided in this repo. These are sets of CSV files with region-specific data. To run the model with updated data, op then VisionEval.Rproj file in R Studio and use the verpsm() commmand. Alternatively, setwd to models\VERSPM, open the run_model.R file in RStudio at that location and run the sections of code directly. 

# Outputs
Run outputs are stored in the models\VERSPM\Datastore folder. These can opened in R or Python using the notebooks in psrc_scripts\validation.