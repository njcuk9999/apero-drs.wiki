# NIRPS General documentation

1) [File structure](https://github.com/njcuk9999/apero-drs/wiki/file-structure#nirps-group-nirps) - The UdeM file structure
2) [Tools](https://github.com/njcuk9999/apero-drs/wiki/apero-tools) - Instructions on using tools (apero_get, apero_astrometrics, lbl etc)
3) [Login details](https://github.com/njcuk9999/apero-drs/wiki/nirps-general#login-details) - Login to UdeM machines
4) [Github](https://github.com/njcuk9999/apero-drs/wiki/nirps-general#github) - Github instructions
5) [Python](https://github.com/njcuk9999/apero-drs/wiki/nirps-general#python) - python instruments
6) [APERO setup](https://github.com/njcuk9999/apero-drs/wiki/nirps-general#apero-setup) - The current setup and profiles for APERO
    - [NIRPS HA](https://github.com/njcuk9999/apero-drs/wiki/nirps-general#nirps-ha)
    - [NIRPS HE](https://github.com/njcuk9999/apero-drs/wiki/nirps-general#nirps-he)
7) [APERO data demos](https://github.com/njcuk9999/apero_demo) - Some demonstrations for understanding APERO reduced data.
8) [How do I get the data manually?](https://github.com/njcuk9999/apero-drs/wiki/How-do-I-get-data)
9) [APERO Astrometric database](https://docs.google.com/spreadsheets/d/1dOogfEwC7wAagjVFdouB1Y1JdF9Eva4uDW6CTZ8x2FM/edit?usp=sharing) - Look here for an objects name
10) [APERO Reject list](https://docs.google.com/spreadsheets/d/1gvMp1nHmEcKCUpxsTxkx-5m115mLuQIGHhxJCyVoZCM/edit#gid=1847598400) - Add objects here that need rejecting from APERO.
11) [APERO reduction interface (NIRPS) - password protected](http://apero.exoplanets.ca/ari/nirps/) - Summary of APERO reductions for NIRPS (stats, plots and downloads)
12) [APERO checks](https://github.com/njcuk9999/apero-drs/wiki/APERO-Checks) - Online and offline reduction babysitting
13) [APERO request form](https://docs.google.com/forms/d/e/1FAIpQLSev3v7EnHq2KyQyVWlDikA8-tDzMINYZA0SkYz93vAanpIdhA/viewform) - form to request APERO data from UdeM
14) [UdeM NIRPS Meeting Notes](https://docs.google.com/document/d/1PuxsI05V2LVM9YyJnUVPvxfdsKNpxE_awTcPctX9S0k/edit?usp=sharing) - notes for previous and for discussion in future meetings

<br/><br/>
<br/><br/>

***


## Login details

nirps-client@maestria.astro.umontreal.ca    (Working)

nirps-client@rali.astro.umontreal.ca    (APERO, LBL reduction only)


i.e.

```
ssh -XY -oport=5822 nirps-client@maestria.astro.umontreal.ca
```


Password: Ask Neil, Etienne, Frederique, Charles, Thomas

<br/><br/>
<br/><br/>

***



## Github

The `nirps-admin`, `nirps-client` accounts are linked by ssh-key to the apero-drs GitHub account.

If possible please do not change the code in the `/cosmos99` directories directory.

Instead, correct the code locally, commit to GitHub and checkout / pull on `/cosmos99`

<br/><br/>
<br/><br/>

***


## Python

Please do not install any packages to the base conda environment.

### Create New environment

	conda create --name={conda env name} python=3.9

### See current environments

	conda env list

### Remove environment

	conda remove --name {conda env name} --all


<br/><br/>
<br/><br/>

***

## APERO setup

This is the current profiles to use on maestria or rali for nirps

### NIRPS HA

Login to account:
```
>> ssh -XY nirps-client@maestria
```
{apero conda env} steps:
```
>> conda deactivate    // 5 times
>> conda activate apero-env-07
```
{apero profile source} steps (choose between online and offline reductions):
```
>> nirps_ha_online
```
or
```
>> nirps_ha_offline
```

### NIRPS HE

Login to account:
```
>> ssh -XY nirps-client@maestira
```
{apero conda env} steps:
```
>> conda deactivate    // 5 times
>> conda activate apero-env-07
```
{apero profile source} steps (choose between online and offline reductions):
```
>> nirps_he_online
```
or
```
>> nirps_he_offline
```
