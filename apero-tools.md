# Additional tools

- [APERO](https://github.com/njcuk9999/apero-drs/wiki/apero-tools#apero)
   - [APERO go](https://github.com/njcuk9999/apero-drs/wiki/apero-tools#apero-go)
   - [APERO get](https://github.com/njcuk9999/apero-drs/wiki/apero-tools#apero-get)
   - [APERO astrometrics](https://github.com/njcuk9999/apero-drs/wiki/apero-tools#apero-astrometrics)

- [APERO utils](https://github.com/njcuk9999/apero-drs/wiki/apero-tools#apero-utils)
   - [APERO reduction interface (ARI)](https://github.com/njcuk9999/apero-drs/wiki/apero-tools#apero-reduction-interface-ari)
   - [APERO manual trigger](https://github.com/njcuk9999/apero-drs/wiki/apero-tools#apero-manual-trigger)
   - [APERO raw data checks](https://github.com/njcuk9999/apero-drs/wiki/apero-tools#apero-raw-data-checks)
   - [APERO red checks](https://github.com/njcuk9999/apero-drs/wiki/apero-tools#apero-red-checks)
   - [APERO ARI list get](https://github.com/njcuk9999/apero-drs/wiki/apero-tools#apero-ari-list-get)

- [LBL](https://github.com/njcuk9999/apero-drs/wiki/apero-tools#lbl)
   - [SPIROU Example](https://github.com/njcuk9999/apero-drs/wiki/lbl-spirou)
   - [NIRPS Example](https://github.com/njcuk9999/apero-drs/wiki/lbl-nirps)


<br/><br/>
<br/><br/>

***

## APERO

APERO is the reduction software for SPIROU and NIRPS (Note NIRPS also has an ESO pipeline)

As well as having the recipes to reduce data APERO also comes with a suite of tools.

All APERO tools require to be in a conda environment setup for APERO and having sourced an apero profile.

For `{apero conda env}` and `{apero profile source}` see [APERO setup for NIRPS](https://github.com/njcuk9999/apero-drs/wiki/nirps-general#apero-setup) or [APERO setup for SPIROU](https://github.com/njcuk9999/apero-drs/wiki/spirou-general#apero-setup)

<br/><br/>
<br/><br/>

***


### APERO go

The `apero_go.py` tool will tell you where the various directories are (i.e. the logs, the pre-processed data, the reduced data, the run directory)
Use as follows:

These can be found by running:

```
>> {apero conda env}
>> {apero profile source}
>> apero_go.py --red
```

This will show the reduced directory.
A full explanation can be found [here](http://apero.exoplanets.ca/auto/tool_definitions/default/rdefinition_GO.html)


<br/><br/>
<br/><br/>

***

### APERO get

The `apero_get.py` tool will copy (or symlink) files using the APERO database to a location of your choosing

To run:

```
>> {apero conda env}
>> {apero profile source}
>> apero_get.py --outtypes EXT_E2DS_FF,TELLU_OBJ,TELLU_RECON --fibers=AB --outpath=/home/test/apero-files/ --objnames=Gl699
```

A full explanation and plenty of examples can be found [here](http://apero.exoplanets.ca/auto/tool_definitions/default/rdefinition_GET.html)

For `{apero conda env}` see [APERO setup for NIRPS](https://github.com/njcuk9999/apero-drs/wiki/nirps-general#apero-setup) or [APERO setup for SPIROU](https://github.com/njcuk9999/apero-drs/wiki/spirou-general#apero-setup)



<br/><br/>
<br/><br/>

***


### APERO Astrometrics

The APERO astrometrics recipe allows one to add an object or a set of objects to the astrometrics database (pending list) - to allow APERO to get the best possible coordinates, proper motions and parallax as possible.

Full documentation [here](http://apero.exoplanets.ca/auto/tool_definitions/default/rdefinition_ASTROM.html)

Quick guide:

Single object:
```
>> {apero conda env}
>> {apero profile source}
>> apero_astrometrics.py {OBJECT NAME}
```

Multiple objects:
```
>> conda activate {apero conda env}
>> {apero profile source}
>> apero_astrometrics.py {OBJECT NAME 1},{OBJECT NAME 2},{OBJECT NAME3}
```


For `{apero conda env}` and `{apero profile source}` see [APERO setup for NIRPS](https://github.com/njcuk9999/apero-drs/wiki/nirps-general#apero-setup) or [APERO setup for SPIROU](https://github.com/njcuk9999/apero-drs/wiki/spirou-general#apero-setup)


Notes:
- A list of objects to be added is here: https://docs.google.com/spreadsheets/d/1h3bTwiY1jg1Ic6Fq3HA1zefULLw_27nBDQFoIFeKHH8/edit#gid=0
    - add an "x" when the object is done
    - The main name (Modify main object name) should be column F (without parenthesis) 
- Object names with white spaces need to be surrounded by speech marks (you'll get an error if you don't do this)
    - e.g. "LP 938-71"
- When thinking about naming and aliases
      - APERO turns any white space and punctuation (except - and +) to "_"
      - APERO turns "-" to "M"  and "+" to "P"
      - e.g. TOI-422 would go to TOIM422 and maybe TOI442 is better
      - e.g. K2-999 would go to K2M999  and maybe K2_999 is better
- Some objects are not in SIMBAD (i.e. TOI objects) therefore you need to use a 2MASS or Gaia name
      - Gaia is better
      - For these objects, you will want to "Modify main object name" back to TOIXXX  and add some aliases so that most forms of TOIXXX are covered
           - e.g.  TOIXXX, TOI-XXXX, TOI XXX
- Add Teff to as many objects as possible
    - e.g. from SIMBAD
          - Identifier query --> Output options --> Measurements --> fe/h and "all measurements"
          - Identifier query --> "{OBJECT NAME}" --> Collections of Measurements --> display all measurements 
          - Be careful! The latest one may not be the best one! (One of the newer ones closest to the mean?)
    - As a backup back (worst case) use a main sequence based on spectral type (and say something like "Main sequence estimate Spt=M4" as a reference)
- If you make a mistake please add a comment in this document on the row that was added
    - https://docs.google.com/spreadsheets/d/1dOogfEwC7wAagjVFdouB1Y1JdF9Eva4uDW6CTZ8x2FM/edit?usp=sharing
    - Can also look at this google sheet for naming examples etc

<br/><br/>
<br/><br/>

***


## APERO utils

This is a separate github repository for "additional tools" (and a code dump for other scripts related to APERO).
The github repository can be found here: https://github.com/njcuk9999/apero-utils

<br/><br/>
<br/><br/>

***



### APERO reduction interface (ARI)

This is a first attempt at displaying the APERO database information on a html page so that people can see the status of various reductions in Montreal.

URL to visit page: http://apero.exoplanets.ca/ari/

The {local dir} for the python code can be found here: 
- `/cosmos99/spirou/apero-bin/apero-utils/general/apero_reduction_interface`
- `/cosmos99/nirps/apero-bin/apero-utils/general/apero_reduction_interface`

To run the code (to update the website) do the following:

    >> {apero conda env}
    >> cd {local dir}
    >> python simple_ari.py {profile name}.yaml


where:

- `{profile name}` is one of the yamls in the `apero_reduction_interface` directory
  - These list the apero profiles and directories for each reduction
  - Note all previous reductions will be removed from the ARI tables use the skip options to not regenerate 
other profiles which you do not wish to update now

For `{apero conda env}` and `{apero profile source}` see [APERO setup for NIRPS](https://github.com/njcuk9999/apero-drs/wiki/nirps-general#apero-setup) or [APERO setup for SPIROU](https://github.com/njcuk9999/apero-drs/wiki/spirou-general#apero-setup)

<br/><br/>
<br/><br/>

***


## APERO manual trigger

The APERO manual trigger is meant as a short term solution to an automated trigger. It is meant to combine several steps (many mentioned above) to allow data redution with "one command".

The {local dir} for the python code can be found here: 
- `/cosmos99/spirou/apero-bin/apero-utils/nirps/manual_trigger`
- `/cosmos99/nirps/apero-bin/apero-utils/nirps/manual_trigger`
and the files are available on [github](https://github.com/njcuk9999/apero-utils/tree/master/nirps/manual_trigger)

Current procedure:

- make sym links
- apero_precheck [not functional yet]
- apero_processing
- apero_get 
- ARI [not functional yet]
- LBL [not functional yet]
  - requires matching templates to objects

To run the manual trigger do the following:

    >> {apero conda env}
    >> cd {local dir}
    >> python manual_trigger.py {profile name}.yaml --obsdir={obs dirs}


where:

- `{profile name}` is one of the yamls in the `manual_trigger` directory
- `{obs dirs}` is a single observation directory or a comma no white space separated list of directories
  - i.e. 2023-03-10
  - i.e. 2023-03-10,2023-03-11
  - Note you can leave out the `--obsdir` to reduce all directories
  - Note these 

For `{apero conda env}` and `{apero profile source}` see [APERO setup for NIRPS](https://github.com/njcuk9999/apero-drs/wiki/nirps-general#apero-setup) or [APERO setup for SPIROU](https://github.com/njcuk9999/apero-drs/wiki/spirou-general#apero-setup)

Note the default yaml selects `online_run.ini` as the `apero_processing` controller file.

Use `apero_go.py --run` to display the path to the apero run directory.

Note the online_run.ini assumes reference calibrations have been run already. If running from a blank reduction complete_run.ini should be used instead.
Note that the number of cores `apero_processing` uses is set in these run.ini and may need to be changed.
Note that online_run.ini is now a default run.ini file and needs to be created if it does not exist.


### Profile names

Currently there are a few profiles that can be run these are explained here:

- `{instrument}_profile_online_refcals.yaml`   // run once when starting online reduction for the first time (resets all data in online dir)
- `{instrument}_profile_online.yaml`           // run every time you want to reduce with the online profile
- `{instrument}_profile_offline`               // run once when you want to reduce the full data set (resets all data in offline dir)

Where {instrument} is one of the following:
- `spirou`
- `nirps_ha`
- `nirps_he`


<br/><br/>
<br/><br/>

***


## APERO raw data checks

These checks are designed to check the raw data for validity.
Results of running this code will be sent to: https://docs.google.com/spreadsheets/d/1zvU_XFA1ZOJE111qZKiav7v6ptYveWpDkMHjdhiN06M/edit#gid=2059069236

To run the raw data checks do the following:

    >> {apero conda env}
    >> apero_checks
    >> python apero_raw_data_check.py {profile name}.yaml --obsdir={obs dir}

As a shortcut you can also use `--today` instead of `--obsdir={obs dir}` to run the tests on the most recent observation directory (assuming observation directories are named in the format `YYYY-MM-DD`).
e.g.

    >> {apero conda env}
    >> apero_checks
    >> python apero_raw_data_check.py {profile name}.yaml --today

where:

- `{profile name}` is one of the yamls in the `apero_check` directory
- `{obs dir}` is a single observation directory (e.g. 2023-01-01)
- `{apero conda env}` see [APERO setup for NIRPS](https://github.com/njcuk9999/apero-drs/wiki/nirps-general#apero-setup) or [APERO setup for SPIROU](https://github.com/njcuk9999/apero-drs/wiki/spirou-general#apero-setup)

Note one can leave off the `--obsdir={obs dir}` argument to get a prompt to run the tests for all nights (this will take longer).
Note only one observation directory can exist and the most recent will be used all others will be disregarded.
Note comments have to be added manually on a separate sheet (see the google sheet above).

## Running a single test (with logs on)

Similarly to above:

    >> {apero conda env}
    >> apero_checks
    >> python apero_raw_data_check.py {profile name}.yaml --obsdir={obs dir} --test={test name}

where:

- `{test name}` is the name of the test (the column in the table)


## Adding new tests

All new tests must be added as follows:

1. make a branch from the developer branch of the apero_utils github: https://github.com/njcuk9999/apero-utils
2. Make you test in the same format as those in `apero-utils/nirps/apero_raw_data_check/apero_raw_tests/tests`
3. Copy your test into  `apero-utils/nirps/apero_raw_data_check/apero_raw_tests/tests` (make sure the test name is unique)
4. Update the `__init__.py` file in the `apero-utils/nirps/apero_raw_data_check/apero_raw_tests/tests` directory
5. git push to github and create a pull request, you will get feedback/comments or your test will be approved
6. Once your test is approved and you have verified it is in the master branch you must delete the branch you created for this test



<br/><br/>
<br/><br/>

***


## APERO red checks


These checks are designed to check the APERO reduction data validity.
Results of running this code will be sent to: https://docs.google.com/spreadsheets/d/1zvU_XFA1ZOJE111qZKiav7v6ptYveWpDkMHjdhiN06M/edit#gid=2059069236

To run the reduced checks do the following:

    >> {apero conda env}
    >> apero_checks
    >> python apero_red_check.py {profile name}.yaml --obsdir={obs dir}

As a shortcut you can also use `--today` instead of `--obsdir={obs dir}` to run the tests on the most recent observation directory (assuming observation directories are named in the format `YYYY-MM-DD`).
e.g.

    >> {apero conda env}
    >> apero_checks
    >> python apero_red_check.py {profile name}.yaml --today

where:

- `{profile name}` is one of the yamls in the `apero_check` directory
- `{obs dir}` is a single observation directory (e.g. 2023-01-01)
- `{apero conda env}` see [APERO setup for NIRPS](https://github.com/njcuk9999/apero-drs/wiki/nirps-general#apero-setup) or [APERO setup for SPIROU](https://github.com/njcuk9999/apero-drs/wiki/spirou-general#apero-setup)

Note one can leave off the `--obsdir={obs dir}` argument to get a prompt to run the tests for all nights (this will take longer).
Note only one observation directory can exist and the most recent will be used all others will be disregarded.
Note comments have to be added manually on a separate sheet (see the google sheet above).

## Running a single test (with logs on)

Similarly to above:

    >> {apero conda env}
    >> apero_checks
    >> python apero_red_check.py {profile name}.yaml --obsdir={obs dir} --test={test name}

where:

- `{test name}` is the name of the test (the column in the table)


## Adding new tests

All new tests must be added as follows:

1. make a branch from the developer branch of the apero_utils github: https://github.com/njcuk9999/apero-utils
2. Make you test in the same format as those in `apero-utils/nirps/apero_raw_data_check/apero_raw_tests/tests`
3. Copy your test into  `apero-utils/nirps/apero_raw_data_check/apero_raw_tests/tests` (make sure the test name is unique)
4. Update the `__init__.py` file in the `apero-utils/nirps/apero_raw_data_check/apero_raw_tests/tests` directory
5. git push to github and create a pull request, you will get feedback/comments or your test will be approved
6. Once your test is approved and you have verified it is in the master branch you must delete the branch you created for this test





<br/><br/>
<br/><br/>

***

## APERO ARI list get

Copy files for an ARI list or a directory of ARI lists into a directory and add to a tar (if requested).

Currently, this is symbolically linked here:
```
cd /home/nirps-client/ARI_download
```

Use as follows:

1. create a directory for the request (e.g. request_YYYY_MM_DD )
2. make a "files" and a "lists" sub-directory i
3. run `python ari_smart_download.py request_YYYY_MM_DD/files --dir request_YYYY_MM_DD/lists --tar=request_YY_MM_DD/request_YY_MM_DD.tar.gz`

the lists just have to be the text file from ARI (as many as you like)
it will create a tar that you can then put "somewhere" for someone to download

you can also add a single file, or have a user input path manually, it's a very crude apero_get (faster than using apero_get if you have ARI list txt files to start with).

<br/><br/>
<br/><br/>

***

## LBL

The line by line method is a way to produce radial velocities for extracted echelle spectrograph observations.
More information can be found on the [lbl website](https://lbl.exoplanets.ca/) and the [lbl github](https://github.com/njcuk9999/lbl)

The simplest way to use LBL is with the wrapper scripts

To run the code do the following:

    >> conda deactivate   // (x 5)
    >> conda activate lbl-env
    >> cd {local dir}
    >> python {wrap script}

### SPIRou examples

SPIRou specific instructions can be found [here](https://github.com/njcuk9999/apero-drs/wiki/lbl-spirou)
this includes the `{local dir}` and `{wrap script}` for SPIRou.


### NIRPS examples

NIRPS specific instructions can be found [here](https://github.com/njcuk9999/apero-drs/wiki/lbl-nirps)
this includes the `{local dir}` and `{wrap script}` for NIRPS_HA and NIRPS_HE.

<br/><br/>
<br/><br/>

***

