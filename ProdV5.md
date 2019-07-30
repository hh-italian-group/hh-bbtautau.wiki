# Production v5 instructions

## Framework installation

1. Install framework on **lxplus6** in a prod workspace directory without creating CMSSW release area
    ```shell
    curl -s https://raw.githubusercontent.com/hh-italian-group/h-tautau/prod_v5/install_framework.sh | bash -s prod 4
    ```

2. Check framework production functionality interactively for a few samples
    ```shell
    cd CMSSW_10_2_16/src
    cmsenv
    # choose one sample and if not in Pisa/lxplus download it and put the correct path in the txt. For example
    echo /afs/cern.ch/work/m/mgrippo/Run2018_hh_bbtautau/CMSSW_10_2_11/src/miniAOD_Signal_SM/0863FEA7-6BB1-E811-A49A-A0369FC5E51C.root > signal_SM_2017.txt
    # Run in local interactively
    cmsRun h-tautau/Production/python/Production.py fileList=signal_SM.txt fileNamePrefix=file: anaChannels=all applyTriggerMatch=True sampleType=MC_17 runSVfit=False runKinFit=False tupleOutput=signal_try.root maxEvents=100 storeLHEinfo=True saveGenParticleInfo=True isEmbedded=False
    # Same for data Tau 2017
    echo /afs/cern.ch/work/m/mgrippo/Run2019_hh_bbtautau_slc7/CMSSW_10_2_14/src/data2017/040B1CD3-9437-E811-8D93-A4BF01158FE0.root > Taudata_Tau_2017_B.txt
    # Run in local interactively
    cmsRun h-tautau/Production/python/Production.py fileList=data_Tau_2017.txt fileNamePrefix=file: anaChannels=tauTau applyTriggerMatch=True sampleType=Run2017 tupleOutput=data2017.root runSVfit=False runKinFit=False maxEvents=100
    ```

3. Install framework in Pisa
    ```shell
    curl -s https://raw.githubusercontent.com/hh-italian-group/h-tautau/prod_v5/install_framework.sh | bash -s prod 4
    cd CMSSW_10_2_16/src
    cmsenv
    ./run.sh TupleMerger --help
    ```

## Setup CRAB working environment on lxplus6
Each time after login:
```shell
source /cvmfs/cms.cern.ch/crab3/crab.sh #or .csh 
voms-proxy-init --voms cms --valid 168:00
cd CMSSW_DIR/src
cmsenv
cd h-tautau/Production/crab
```

## Production spreadsheet legend

- **done**: all crab jobs are successfully finished
- **tuple**: tuples for a task that have all crab jobs successfully finished are merged and copied to the central storage (in the stage out site or in the cernbox)
- if samples are finished at **99%** are considered finished, so you should the full procedure explained in the following parts

## Production workflow

Steps 2-6 should be repeated periodically, 1-2 times per day, until the end of the production.

1. Submit jobs
    ```shell
    ./submit.py --work-area work-area_$YEAR --cfg ../python/Production.py --site T2_IT_Legnaro --output hh_bbtautau_prod_v5_$YEAR config/$YEAR/config1 [config/$YEAR/config2] ...
    ```
    * Submit each year and be carefull to use different output folders
    * PS better to submit each year and wait that the 50% of jobs are finished to submit the others

2. Check jobs status
    ```shell
    ./multicrab.py --workArea work-area_$YEAR --crabCmd status
    ```
    
    Analyze output of the status command for each task:

    1. If few jobs were failed without any persistent pattern, resubmit them:
        ```shell
        crab resubmit -d work-area_$YEAR/TASK_AREA
        ```
    2. If significant amount of jobs are failing, one should investigate the reason and take actions accordingly. For more details see the CRAB troubleshoot section below.
    3. If all jobs are successfully finished (or 99%), move task area from 'work-area_$YEAR' into 'finished_$YEAR' directory (create it if needed).
        ```shell
        # mkdir -p finished_$YEAR
        mv work-area/TASK_AREA finished_$YEAR/
        ```
    Before moving the directory, make sure that all jobs has or 'failed' or 'finished', otherwise wait (use kill command, if necessary).

    4. Create task lists for tasks in 'finished' directory and transfer them into stage out server.
        ```shell
        if [ -d current-check_$YEAR ] ; then rm -rf prev-check_$YEAR ; mv current-check_$YEAR prev-check_$YEAR ; fi
        mkdir current-check_$YEAR
        for NAME in finished_$YEAR ; do ./create_job_list.sh $NAME | sort > current-check_$YEAR/$NAME.txt ; done
        ```
    5. For all tasks from 'finished_$YEAR' (especially if they are 99%) create crab reports
        ```shell
        # mkdir -p crab_results_$YEAR
        $YEAR/finished e fai il loop per for YEAR in 2016
        for NAME in $YEAR/finished ; do for JOB in $(ls $NAME) ; do if [ ! -f "$NAME/$JOB/results/&JOB.tar..." ] ; then echo "$NAME/$JOB" ; crab report  -d "$NAME/$JOB" ; tar -czvf crab_results_$YEAR/$JOB.tar.gz $NAME/$JOB/results/ ; fi ; done ; done
        ``` 
       in order to have the possibility to run the jobs that are missing.
       
    6. Update prod_v5_$YEAR spreadsheet accordingly. If the jobs are finished at 99% report this on the spreadsheet
        ```shell
        for NAME in finished_$YEAR ; do echo "$NAME:" ; if [ -f prev-check_$YEAR/$NAME.txt ] ; then diff current-check_$YEAR/$NAME.txt prev-check_$YEAR/$NAME.txt ; else cat current-check_$YEAR/$NAME.txt ; fi ; done
        ```
3. Now the stage out is done in Legnaro, so before doing merge we should copy files from Legnaro to Pisa. So in order to check files there and transfer them to Pisa you should do the following steps in Pisa:
    1. run voms-proxy-init --voms cms --valid 168:00 (no cms environment)
    2. check the directory:
       ```shell
       gfal-ls -l "srm://t2-srm-02.lnl.infn.it:8443/srm/managerv2?SFN=/pnfs/lnl.infn.it/data/cms/store/user/$LXPLUS_USER/hh_bbtautau_prod_v5_$YEAR”
        ```
    3. then you have to copy the files on gridui (where you expect to run the merging code); you should create a folder where inside you should copy folder by folder the samples:
       ```shell
       ./AnalysisTools/Run/python/gfal-cp.py T2_IT_Legnaro:/store/user/mgrippo/hh_bbtautau_prod_v5_$YEAR/$SAMPLE_FOLDER $OUTPUT_FOLDER_IN_GRIDUI_PER_YEAR
        ```
      PS. if it fails before end of download, you should delete the last downloaded file (not all) and rerun the script

4. Submit merge jobs output files on the stage out server (before running this procedure the software has to be installed).
    1. If some merge jobs were already created during the previous iteration, use find_new_jobs.sh to create list of new
       jobs to submit.
        * N.B. The file current-check_$YEAR/*.txt has to be transferred from lxplus to stage out server in the src directory in order to run find_new_jobs.sh.
        ```shell
        ./h-tautau/Instruments/find_new_jobs.sh current-check_$YEAR/finished.txt output_$YEAR/tuples > finished_$YEAR.txt
        ```
        * N.B. Check that in the created job lists there are no jobs which are still running in batch system queue for merge (bjobs command on gridui). In case remove these jobs.

    2. Submit merge jobs in the interactive queue in stage out server Pisa on fai machine (bsub -Is -n 1 -q fai -a "docker-sl6" /bin/bash), using the following command line, where CRAB_OUTPUT_PATH is the folder in Pisa where you copied the files from Legnaro:
       ```shell
        ./h-tautau/Instruments/submit_tuple_hadd.sh interactive finished_$YEAR.txt output_$YEAR/merge CRAB_OUTPUT_PATH
        ```

    3. Collect finished jobs (this script can be run as many times as you want).
        ```shell
        ./h-tautau/Instruments/collect_tuple_hadd.sh output_$YEAR/merge output_$YEAR/tuples
        ```
    

5. Split large merged files into several parts in order to satisfy cernbox requirement that file size should be less than 50GB.
    ```shell
    # mkdir -p output_$YEAR/tuples_split
    ./h-tautau/Instruments/python/split_tuple_file.py --input output_$YEAR/tuples/SAMPLE.root --output output_$YEAR/tuples_split/SAMPLE.root
    # copy split files back into the original directory
    mv output_$YEAR/tuples_split/SAMPLE*.root output_$YEAR/tuples
    ```

6. Transfer tuple files into the local tuple storage. Pisa: /gpfs/ddn/cms/user/androsov/store/cms-it-hh-bbtautau/Tuples$YEAR_v5/.
    * For 100% complete tasks use Full sub-directory.
    ```shell
    # Full
    rsync -auv --chmod=g+rw --exclude '*sub[0-9].root' --exclude '*recovery[0-9].root' --dry-run output_$YEAR/tuples/*.root /gpfs/ddn/cms/user/androsov/store/cms-it-hh-bbtautau/Tuples$YEAR_v5/Full
    # if everything ok
    rsync -auv --chmod=g+rw --exclude '*sub[0-9].root' --exclude '*recovery[0-9].root' output_$YEAR/tuples/*.root /gpfs/ddn/cms/user/androsov/store/cms-it-hh-bbtautau/Tuples$YEAR_v5/Full
    ```
    * Update prod_v5_$YEAR spreadsheet accordingly.
    * Tuples the will be transfered by the production coordinator into the central prod_v5_$YEAR cernbox directory: /eos/user/k/kandroso/cms-it-hh-bbtautau/Tuples$YEAR_v4.

7. Transfer crab results in /gpfs/ddn/cms/user/androsov/store/cms-it-hh-bbtautau/Tuples$YEAR_v5/crab_results_$YEAR
   ```shell
    scp -r $LXPLUS_USERNAME@lxplus6.cern.ch:/$PATH_FROM_LXPLUS/crab_results_$YEAR /gpfs/ddn/cms/user/androsov/store/cms-it-hh-bbtautau/Tuples$YEAR_v5/crab_results_$YEAR
    ```

8. When all production is over, after few weeks of safety delay, delete remaining crab output directories and root files in your area to reduce unnecessary storage usage.

## CRAB troubleshoot
1. Common failure reasons
    * Jobs are failing due to memory excess.

        **Solution** Resubmit jobs requiring more memory per job, e.g.:
        ```shell
        crab resubmit --maxmemory 4000 -d work-area_$YEAR/TASK_AREA
        ```
    * Jobs are failing on some servers

        **Solution** Resubmit jobs using black or white list, e.g.:
        ```shell
        crab resubmit --siteblacklist=T2_IT_Pisa -d work-area_$YEAR/TASK_AREA
        # OR
        crab resubmit --sitewhitelist=T2_IT_Pisa -d work-area_$YEAR/TASK_AREA
        ```
2. How to create recovery task.
    Do this, only if problem can't be solved using crab resubmit and recipes suggested in the previous points.
    Possible reasons to create a recovery task are:
    * Some jobs persistently exceed execution time limit, so smaller jobs should be created.
    * Some bugs in the code which are relevant only in a rare conditions which were met for some jobs in the task.
        * if bug is can affect also the successfully finished jobs, the entire task should be re-run from scratch.

    Here are the steps to create recovery task:
    1. Fix all bugs in the code, if there are any.
    2. Wait until all job has or 'finished' or 'failed' status.
    3. Retrieve crab report:
        ```shell
        crab report -d finished-partial/TASK_AREA
        ```
    4. Use file 'results/notFinishedLumis.json' in the task area as the lumi mask for the recovery task.
        Create recovery task using submit.py:
        ```shell
        ./submit.py --work-area work-area --cfg ../python/Production.py --site T2_IT_Legnaro --output hh_bbtautau_prod_v5 --jobNames FAILED_TASK_NAME --lumiMask finished-partial/TASK_AREA/results/notFinishedLumis.json --jobNameSuffix _recovery1 FAILED_TASK_CFG
        ```
    5. Follow production workflow procedure.

3. Create prepare local jobs (when there are few jobs failed):
    1. Once you have setup the environment, you need to create the CRAB project directory for your task. If you         have already submitted the task you can simply cd to the project directory created at submission time or create it with the crab remake command; 
    2. have not yet submitted the task, do it with the --dryrun option 
    Once the CRAB project directory is created, execute
    ```shell
    crab preparelocal --dir = <PROJECTDIR>
    ```
    and then execute locally the script that is created.

