The command to for job submission is: `sumit.py -s job.json`. It needs two configuration files, one is to configure each jobs ( *job.json* ), and the other one is to prepare the input files for each tuning job ( *parameters.json* ). 
# Job configuration
The content of *job.json*.
```json
{
    "pythia_process": "ATLAS_2017_I1519428_BiasedProduction.cmnd",
    "detector_cfg": "atlas_detector_cfg.yoda",
    "nEventsPerRun": "1M",
    "nEventsPerJob": "10k",
    "seed": 3,
    "rivet_analysis": "ATLAS_2017_I1519428",
    "parameters": "parameters.json"
}
```
# Parameter configuration
It's the *parameters.json* in the Job configuration file.
```json
{
    "DOE": "factorial",
    "variables": [
    {
        "id_": 0,
        "name": "SigmaProcess:alphaSvalue",
        "nickname": "SPalphaS",
        "description": "The alpha_s value at scale M_Z",
        "min_": 0.12,
        "nominal": 0.13,
        "max_": 0.15,
        "values": 5
    },
    {
        "id_": 1,
        "type_": "atlas",
        "name": "/Jet/Resolution",
        "nickname": "jr",
        "description": "jet resolution in pT bin of [200, 1000] GeV",
        "min_": 0.04,
        "nominal": 0.05,
        "max_": 0.07,
        "values": 5,
        "eta": 0.0,
        "phi": 500
    }
    ]
}
```
A brief explanation:
*   *DOE* can be "one-to-one" or "factorial".
*   *values* can be a value, which means number of values to generate, or a list of values, which will be used in job production.