Before starting production compile CacheTupleProducer executible:
```sh
./run.sh CacheTupleProducer --help
```

Command line example
```sh
./h-tautau/Instruments/python/submit_cache_producer.py --input /gpfs/ddn/cms/user/androsov/store/cms-it-hh-bbtautau/Tuples2016_v5/Full --output output/Tuples2016_v5/None --central-output /gpfs/ddn/cms/user/androsov/store/cms-it-hh-bbtautau/Tuples2016_v5/Cache/None --pattern 'GluGluToHHTo2B2Tau.*\.root' --unc-sources None --period Run2016 --queue cms
```
Tips:
- Run `submit_cache_producer.py --help` to see more command line options.
- Run `submit_cache_producer.py` again to collect the jobs.
- If job has failed, fix the reason that caused the failure, manually remove the job output directory and re-run `submit_cache_producer.py`. 

Output folders:
- Cache/None: central ES
- Cache/TauES: tau ES 
- Cache/JetTotal: total jet unc 
- Cache/JetMerged: jet uncertainties variation using the merged definition of the sources (11 sources per year)
- Cache/Jet...: splot jet unc source for the big files if needed