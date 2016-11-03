# Installation instructions

## How to install on Scientific Linux 6 with CMSSW

The recommended way to install hh-italian-group framework is by using install_framework.sh script located in https://github.com/hh-italian-group/hh-bbtautau/blob/master/Run/install_framework.sh
```shell
curl -s https://raw.githubusercontent.com/hh-italian-group/hh-bbtautau/master/Run/install_framework.sh | bash -s MODE [N_JOBS] [CMSSW_RELEASE]
```
where MODE is the installation mode: *prod* for tuples production, *ana* for tuples analysis, and *limits* for limits extraction; N_JOBS is the number of jobs to run simultaneous during the compilation (default 4), CMSSW_RELEASE is the CMSSW release (default value depends on the installation mode).

Examples:
```shell
# For tuples production
curl -s https://raw.githubusercontent.com/hh-italian-group/hh-bbtautau/master/Run/install_framework.sh | bash -s prod
# For tuples analysis
curl -s https://raw.githubusercontent.com/hh-italian-group/hh-bbtautau/master/Run/install_framework.sh | bash -s ana
# For limits extraction
curl -s https://raw.githubusercontent.com/hh-italian-group/hh-bbtautau/master/Run/install_framework.sh | bash -s limits
```

### **OBSOLETE** Installation for tuple production

```shell
# Prepare CMSSW release area
export SCRAM_ARCH=slc6_amd64_gcc530
cmsrel CMSSW_8_0_20
cd CMSSW_8_0_20/src
cmsenv
# MVAMET packages
git cms-addpkg RecoMET/METPUSubtraction
git cms-addpkg DataFormats/METReco
git remote add -f mvamet https://github.com/rfriese/cmssw.git
git checkout mvamet/mvamet8020 -b mvamet
mkdir RecoMET/METPUSubtraction/data
cd RecoMET/METPUSubtraction/data
wget https://github.com/rfriese/cmssw/raw/MVAMET2_beta_0.6/RecoMET/METPUSubtraction/data/weightfile.root
cd $CMSSW_BASE/src
# SVfit packages
git clone git@github.com:veelken/SVfit_standalone.git TauAnalysis/SVfitStandalone
cd TauAnalysis/SVfitStandalone
git checkout HIG-16-006
cd ../..
# HHKinFit2 packages
git clone git@github.com:hh-italian-group/HHKinFit2.git HHKinFit2/HHKinFit2
# hh-italian-group packages
git clone git@github.com:hh-italian-group/AnalysisTools.git
git clone git@github.com:hh-italian-group/h-tautau.git
# Prepare analysis working area
./AnalysisTools/Run/install.sh ../build AnalysisTools h-tautau
# Build
scram b -j4
```

### **OBSOLETE** Installation for tuple analyses
```shell
# Prepare CMSSW release area
export SCRAM_ARCH=slc6_amd64_gcc530
cmsrel CMSSW_8_0_20
cd CMSSW_8_0_20/src
cmsenv
# SVfit packages
git clone git@github.com:veelken/SVfit_standalone.git TauAnalysis/SVfitStandalone
cd TauAnalysis/SVfitStandalone
git checkout HIG-16-006
cd ../..
# HHKinFit2 packages
git clone git@github.com:hh-italian-group/HHKinFit2.git HHKinFit2/HHKinFit2
# LeptonEfficiencies packages
git clone git@github.com:hh-italian-group/LeptonEff-interface.git HTT-utilities
git clone git@github.com:CMS-HTT/LeptonEfficiencies.git HTT-utilities/LepEffInterface/data
# hh-italian-group packages
git clone git@github.com:hh-italian-group/AnalysisTools.git
git clone git@github.com:hh-italian-group/h-tautau.git
git clone git@github.com:hh-italian-group/hh-bbtautau.git
# Prepare analysis working area
./AnalysisTools/Run/install.sh ../build AnalysisTools h-tautau hh-bbtautau
```

### **OBSOLETE** Installation for limit extraction and tuple analyses
```shell
# Prepare CMSSW release area
export SCRAM_ARCH=slc6_amd64_gcc491
cmsrel CMSSW_7_4_7
cd CMSSW_7_4_7/src
cmsenv
# Combine tool
git clone https://github.com/cms-analysis/HiggsAnalysis-CombinedLimit.git HiggsAnalysis/CombinedLimit
cd HiggsAnalysis/CombinedLimit
git checkout v6.3.0
cd ../..
# CombineHarvester package
git clone https://github.com/cms-analysis/CombineHarvester.git
# HH stat tools
git clone git@github.com:hh-italian-group/HHStatAnalysis.git
cd HHStatAnalysis
git checkout ttbb-it
cd ..
# SVfit packages
git clone git@github.com:veelken/SVfit_standalone.git TauAnalysis/SVfitStandalone
cd TauAnalysis/SVfitStandalone
git checkout dd7cf43e3f930040959f7d700cef976307d7cec3
cd ../..
# HHKinFit2 packages
git clone git@github.com:hh-italian-group/HHKinFit2.git HHKinFit2/HHKinFit2
# LeptonEfficiencies packages
git clone git@github.com:hh-italian-group/LeptonEff-interface.git HTT-utilities
git clone git@github.com:CMS-HTT/LeptonEfficiencies.git HTT-utilities/LepEffInterface/data
# hh-italian-group packages
git clone git@github.com:hh-italian-group/AnalysisTools.git
git clone git@github.com:hh-italian-group/h-tautau.git
git clone git@github.com:hh-italian-group/hh-bbtautau.git
# Prepare analysis working area
./AnalysisTools/Run/install.sh ../build AnalysisTools h-tautau hh-bbtautau
# Build
scram b -j4
```

## How to install on Mac OS X

#### 0. Prerequisites
a) Install MacPorts from https://www.macports.org/ following the instructions.

b) create *$HOME/login.sh* with environment setup and *source* it in *$HOME/.bashrc* (or other init config file, depending on your shell).
Example of *$HOME/login.sh* is listed below.
Please, adjust variables according your setup.
```shell
# login.sh
export CMSSW_RELEASE_BASE_SRC=$HOME/workspace/cmssw # CMSSW source directory (see next steps)
export PATH=/opt/local/bin:/usr/local/bin:/usr/bin:/bin

launchctl setenv CMSSW_RELEASE_BASE_SRC "$CMSSW_RELEASE_BASE_SRC"
```
Apply environment from *$HOME/login.sh*:
```shell
 $ source $HOME/login.sh
 ```

c) Clone CMSSW source code
```shell
$ mkdir -p "$CMSSW_RELEASE_BASE_SRC"
$ cd "$CMSSW_RELEASE_BASE_SRC"
$ git clone git@github.com:cms-sw/cmssw.git .
$ git checkout CMSSW_7_6_X
```

d) Install MacPorts packages.
```shell
$ sudo port install cmake boost kerberos5 root6 xrootd
```

#### 1. Clone repositories
```shell
$ cd MY_WORKING_DIRECTORY
$ git clone git@github.com:hh-italian-group/AnalysisTools.git
$ git clone git@github.com:hh-italian-group/h-tautau.git
$ git clone git@github.com:hh-italian-group/hh-bbtautau.git
```

#### 2. Prepare analysis working area
```shell
$ ./AnalysisTools/Run/install.sh build AnalysisTools h-tautau hh-bbtautau
```

## Open projects with QtCreator

a) Install QtCreator from http://www.qt.io/download/

b) Start QtCreator and click "Open Project".

c) Choose *CMakeLists.txt* in the project root directory.
If asked for cmake path, choose */opt/local/bin/cmake*

d) Set build path to MY_WORKING_DIRECTORY/build/PROJECT_NAME

e) Run cmake.

f) Open project configuration:
- set Build Environment path to */opt/local/bin:/usr/local/bin:/usr/bin:/bin*
- set Run Working directory to MY_WORKING_DIRECTORY

g) Build the project (use <kbd>Cmd ⌘</kbd><kbd>B</kbd>)

#### Tips

- To add new file: create in outside of the qtcreator (for example, "*touch my_file.h*") and rerun cmake.
- It is possible to running and debug the code within the qtcreator
