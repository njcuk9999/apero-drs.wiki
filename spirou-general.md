# SPIROU General documentation

1) [File structure](https://github.com/njcuk9999/apero-drs/wiki/file-structure#spirou--group-spirou)
2) [Tools](https://github.com/njcuk9999/apero-drs/wiki/apero-tools)
3) [Login details](https://github.com/njcuk9999/apero-drs/wiki/spirou-general#login-details)
4) [Github](https://github.com/njcuk9999/apero-drs/wiki/spirou-general#github)
5) [Python](https://github.com/njcuk9999/apero-drs/wiki/spirou-general#python)
6) [APERO setup](https://github.com/njcuk9999/apero-drs/wiki/spirou-general#apero-setup)

<br/><br/>
<br/><br/>

***


## Login details

spirou-client@maestria.astro.umontreal.ca    (Working)

spirou-client@rali.astro.umontreal.ca    (APERO, LBL reduction only)

i.e.

```
ssh -XY -oport=5822 spirou-client@maestria.astro.umontreal.ca
```



Password: Ask Neil, Etienne, Frederique, Charles, Thomas



<br/><br/>
<br/><br/>

***



## Github

The `spirou-admin`, `spirou-client` accounts are linked by ssh-key to the apero-drs GitHub account.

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

### SPIROU

Login to account:
```
>> ssh -XY spirou-client@maestira
```
{apero conda env} steps:
```
>> conda deactivate    // 5 times
>> conda activate apero-env-07
```
{apero profile source} steps:
```
>> spirou_07276
```

