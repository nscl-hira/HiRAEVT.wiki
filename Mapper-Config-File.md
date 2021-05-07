## Config file parameters

The mapper config file is a JSON file that must specify the following key:value pairs. The type of the value is 
- `"inputDirecotry":type(string)`: The directory to load the input root file
- `"outputDirecotry":type(string)`: The directory to output mapped root file
- `"experimentNumber":type(int)`: A unique number identifying the experiment (often NSCL exp number). The output and input TTrees are assumed to have the name `Format("E%d", experimentNumber)`.
- `"modules":type(jsonArray)`: This is the list of RootModules to read from the tree. See below.
- `"detectors":type(jsonArray)`: This is the list of detectors to map. See below.

Important to note, all file paths in the config file must be full paths, enviroment variables and "~" will not be expanded.

## Module list

## Detector list

## Example file
```
{
    "inputDirectory":"~/HiRAEVT/",
    "outputDirectory":"~/HiRAEVT/",
    "experimentNumber":12014,
    "modules" : [
        {
            "moduleType":"HTRootAdc",
            "moduleName":"adc2"},
        {
            "moduleType":"HTRootCAEN1x90",
            "moduleName":"tdc1"}
    ],
    "detectors": [
        {
            "detectorType":"HTSimpleDetector",
            "detectorName":"HPGe",
            "fEnergy": {
                "moduleName":"adc2",
                "ch":2},
            "fTime": {
                "moduleName":"tdc1",
                "ch":7}},
        {
            "detectorType":"HTSimpleDetector",
            "detectorName":"Si.dE",
            "fEnergy": {
                "moduleName":"adc2",
                "ch":0},
            "fTime": {
                "moduleName":"tdc1",
                "ch":5}
        }
    ]
}

```