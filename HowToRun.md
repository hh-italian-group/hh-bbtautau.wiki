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

## How to run tuple production interactively

1. Create text file with list of the input files (e.g. 'TTbar.txt')

 Example:
 ```
 /store/mc/RunIISpring16MiniAODv2/TTJets_TuneCUETP8M1_13TeV-amcatnloFXFX-pythia8/MINIAODSIM/PUSpring16RAWAODSIM_80X_mcRun2_asymptotic_2016_miniAODv2_v0-v1/10000/00D85087-7925-E611-BE0A-6C3BE5B59200.root
 /store/mc/RunIISpring16MiniAODv2/TTJets_TuneCUETP8M1_13TeV-amcatnloFXFX-pythia8/MINIAODSIM/PUSpring16RAWAODSIM_80X_mcRun2_asymptotic_2016_miniAODv2_v0-v1/10000/0C37694B-7325-E611-9E01-0025904C66F4.root
 ```

2. Run Production.py to produce event tuples.

The command line parameters:

Name                | Description | Acceptable values
--------------------|-------------|----------------
globalTag           | global tag |
sampleType          | the sample type | Spring15MC, Fall15MC, Spring16MC, Run2015B, Run2015C, Run2015D, Run2016B
ReRunJEC            | whatever to rerun or not jet energy corrections | True, False
applyTriggerMatch   | whatever to apply trigger matching | True, False
fileList            | text file with the list of input files |
fileNamePrefix      | prefix to be added for each file name in the list. For example, if you have files stored somewhere in local, use 'file:/SOME_LOCAL_PATH' |
anaChannels         | list of analysis channels for which event tuples should be produced | all, eTau, muTau, tauTau
energyScales        | list of event energy scales to process | all, Central, TauUp, TauDown, JetUp, JetDown
productionMode      | the production mode | hh
tupleOutput         | name of the output file where to store tuples
runSVfit            | whatever to run SVfit or not | True, False
runKinFit           | whatever to run KinFit or not | True, False
lumiFile            | JSON file with lumi mask for the data |
maxEvents           | max number of events processed | int number

Examples:
```shell
# TTbar
cmsRun h-tautau/Production/python/Production.py fileList=TTbar.txt anaChannels=all applyTriggerMatch=False sampleType=Spring16MC ReRunJEC=True globalTag=80X_mcRun2_asymptotic_2016_miniAODv2_v1 runSVfit=False runKinFit=True tupleOutput=eventTuple_TTbar.root
# eTau Data
cmsRun h-tautau/Production/python/Production.py fileList=RunB_eTau.txt anaChannels=eTau applyTriggerMatch=True sampleType=Run2016B ReRunJEC=True globalTag=80X_dataRun2_Prompt_ICHEP16JEC_v0 runSVfit=False runKinFit=True tupleOutput=eventTuple_RunB_eTau.root lumiFile=h-tautau/Production/json/Cert_271036-274443_13TeV_PromptReco_Collisions16_JSON.txt
```
