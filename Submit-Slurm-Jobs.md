It needs two configuration files, one is to configure each jobs and the other one is to prepare the input files for each tuning job. 
# Job configuration
```json
{
    "pythia_process": "/global/homes/x/xju/mctuning/software/MCTuning/pythia/data/ATLAS_2017_I1519428_BiasedProduction.cmnd",
    "nRuns": 5,
    "nEventsPerRun": "1M",
    "nEventsPerJob": "10k",
    "seed": 3,
    "rivet_analysis": "ATLAS_2017_I1519428",
    "pythia_parameters": "parameters.json"
}
```