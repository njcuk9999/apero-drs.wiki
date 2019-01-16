Each file that comes in is pre-processed first using cal_preprocess.

## Processing Exposures
Each OBJECT file is extracted using cal_extract_RAW.
### Telluric standards
1. obj_mk_tellu is run on the object (AB)
### Other objects
1. obj_fit_tellu is run on the object (AB)
2. cal_CCF_E2DS_FP is run on the object (AB, telluric corrected)
3. cal_CCF_E2DS is run on the object (AB, telluric corrected)
4. Database is updated with extracted values (AB) if trigger is in realtime mode.

## Processing Sequences
When a sequence is completed (based on NEXP/CMPLTEXP), the following steps are taken for each exposure type:
### DARK_DARK
1. cal_DARK is run on seqeunce
2. last dark is cached
### DARK_FLAT
1. entire sequence is cached
### FLAT_DARK
1. entire sequence is cached
### FLAT_FLAT
1. entire sequence is cached
2. cal_BADPIX is run using last flat and previously cached last dark
3. cal_loc_RAW is run on previously cached dark flats, and they are removed from cache
4. cal_loc_RAW is run on previously cached flat darks, and they are removed from cache
### FP_FP
1. entire sequence is cached
### HCONE_HCONE
1. fp files are retrieved from cache
2. cal_SLIT is run on fp files
3. cal_SHAPE is run on hc file and fp files
4. cal_FF_RAW is run on previously cached flats, and they are removed from cache
5. cal_extract_RAW is run on last fp file
6. cal_HC is run using hc file
7. cal_WAVE is run using hc file and last fp file
8. fp files are removed from cache
### polar sequence
1. pol_spirou is run using fibers A and B from all 4 exposures