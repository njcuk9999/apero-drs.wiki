# Additional tools

author: Neil Cook
last update: 2023-03-13

- [APERO reduction interface](https://github.com/njcuk9999/apero-drs/wiki/additional-tools#apero-reduction-interface-ari)
- [APERO manual trigger](https://github.com/njcuk9999/apero-drs/wiki/additional-tools#apero-manual-trigger)
- [APERO astrometrics](https://github.com/njcuk9999/apero-drs/wiki/additional-tools#apero-astrometrics)


***

## Apero reduction interface (ARI)

URL to visit page: http://apero.exoplanets.ca/ari/

    >> {apero conda env}
    >> cd /cosmos99/spirou/apero-bin/apero-utils/general/apero_reduction_interface
    >> python simple_ari.py {profile name}.yaml

where:

- `{profile name}` is one of the yamls in the `apero_reduction_interface` directory
  - These list the apero profiles and directories for each reduction
  - Note all previous reductions will be removed from the ARI tables use the skip options to not regenerate 
other profiles which you do not wish to update now

For `{apero conda env}` and `{apero profile source}` see [APERO setup for NIRPS](https://github.com/njcuk9999/apero-drs/wiki/nirps-general#apero-setup) or [APERO setup for SPIROU](https://github.com/njcuk9999/apero-drs/wiki/spirou-general#apero-setup)

***


## Apero manual trigger

Current procedure:

- make sym links
- apero_precheck [not functional yet]
- apero_processing
- apero_get 
- ARI [not functional yet]
- LBL [not functional yet]
  - requires matching templates to objects


    >> {apero conda env}
    >> cd /cosmos99/spirou/apero-bin/apero-utils/nirps/manual_trigger
    >> python manual_trigger.py {profile name}.yaml --obsdir={obs dirs}

where:

- `{profile name}` is one of the yamls in the `manual_trigger` directory
- `{obs dirs}` is a single observation directory or a comma no white space separated list of directories
  - i.e. 2023-03-10
  - i.e. 2023-03-10,2023-03-11
  - Note you can leave out the `--obsdir` to reduce all directories
  - Note these 

For `{apero conda env}` and `{apero profile source}` see [APERO setup for NIRPS](https://github.com/njcuk9999/apero-drs/wiki/nirps-general#apero-setup) or [APERO setup for SPIROU](https://github.com/njcuk9999/apero-drs/wiki/spirou-general#apero-setup)

***


## APERO Astrometrics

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