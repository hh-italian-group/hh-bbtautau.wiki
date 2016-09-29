# How to run instructions

## General concepts

To run the code use run.sh script: it automatically compiles the code and runs it.
The syntax is following:

```shell
$ ./run.sh --list # list available components
$ ./run.sh comp_name --help # print help about how to run a component with the name "comp_name"
$ ./run.sh comp_name [arg_1] ... [arg_N] # compile and run a component with the name "comp_name"
```

The component *comp_name* should be declared in the file "*comp_name.cxx*".

## How to run tuple analysis

```shell
./run.sh bbmutauAnalyzer CONFIG_NAME TUPLES_PATH OUTPUT_PATH/OUT_NAME_PREFIX SIGNAL_TO_PLOT
# Example
mkdir -p output/results
./run.sh bbmutauAnalyzer hh-bbtautau/Analysis/config/sources_Reduced.cfg /afs/cern.ch/work/k/kandroso/public/hh_ttbb/Tuples2016_v1/muTau output/results/muTau Radion320
```

## How to run limits

```shell
./HHStatAnalysis/StatModels/bin/run_hh_limits.sh STAT_MODEL_NAME SHAPES_PATH OUTPUT_LIMITS_PATH
# Example
./HHStatAnalysis/StatModels/bin/run_hh_limits.sh bbtautau_resonant output/results output/limits
```
