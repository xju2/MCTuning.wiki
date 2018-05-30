It needs two configuration files, one is to configure each jobs and the other one is to prepare the input files for each tuning job. 
# Job configuration
```json
{
    "pythia_process": "ATLAS_2017_I1519428_BiasedProduction.cmnd",
    "nRuns": 5,
    "nEventsPerRun": "1M",
    "nEventsPerJob": "10k",
    "seed": 3,
    "rivet_analysis": "ATLAS_2017_I1519428",
    "pythia_parameters": "parameters.json"
}
```
# Parameter configuration
It's *parameters.json* in the Job configuration file.
```json
{
    "DOE": "one-to-one",
    "variables": [
    {
        "id_": 0,
        "name": "SigmaProcess:alphaSvalue",
        "nickname": "SPalphaS",
        "description": "The alpha_s value at scale M_Z",
        "min_": 0.12,
        "nominal": 0.13,
        "max_": 0.15,
        "values": [0.122]
    }
    ]
}
```