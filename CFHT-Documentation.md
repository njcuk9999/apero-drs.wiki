I wanted to write down how I reduce a SPIRou run using the DRS v0.6.037 at CFHT, taking as an example the recent March 2020 run:

1. source /data/spirou/dev/venv/bin/activate to define the right environment
2. Create a sub-directory 20AQ06 in /data/spirou3
3. Create the right structure of sub-directories in it: raw, reduced, tmp, datadir, plot and in datadir: calibDB, telluDB, msg, runs
4. Copy raw data from the CFHT structure to /data/spirou3/20AQ06/raw: subdirectories have names like 2020-03-10 while at CFHT we use 20AQ06-Mar10
5. rm r and g files
6. Modify the user_config.ini in /data/spirou/dev/config/spirou/ to point to the right 20AQ06 directories
7. apero_reset.py SPIROU will clean the directories
8. define a 20AQ06_limited_run.ini in /data/spirou3/20AQ06/datadir/runs
9. copy the mini_data_0.6.037 calibDB and telluDB directory contents to /data/spirou3/20AQ06/datadir/calibDB and telluDB
10. apero_validate.py SPIROU
11. apero_processing.py SPIROU 20AQ06_limited_run.ini --test=True to see the commands you will run
12. screen
13. apero_processing wit