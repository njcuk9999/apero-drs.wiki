# TERRAPIPE to do list

key:
 - ADD: have algorithms in old drs just need to work with terrapipe
 - REWRITE: have algorithms in old drs but need to re-write to work with terrapipe
 - WRITE: do not currently have

## Codes to add

1) spirou recipes
    - cal_loc  (ADD)
    - cal_shape  (ADD)
    - cal_flat  (ADD)
    - cal_extract  (ADD)
    - cal_drift  (ADD)
    - obj_mk_tellu  (ADD)
    - obj_fit_tellu  (ADD)
    - obj_mk_template  (ADD)
    - pol_spirou  (ADD)
    - cal_ccf  (ADD)
	
2) spirou wrapper scripts
    - obj_spec  (extract --> telluric --> ccf)     (WRITE)
    - obj_pol (extract --> telluric --> polar --> ccf)     (WRITE)
    - tell_tellu_db  (ADD)
    - obj_tellu_db  (ADD)
	
3) user tools
    - drs setup / validate     (REWRITE)
    - drs reset  (ADD)
    - run script     (REWRITE)
    - file explorer + data visualizer (IN PROGRESS)
    - trigger     (REWRITE)
	       
4) dev tools
    - drs install new instrument     (WRITE)
    - drs changelog     (REWRITE)
    - error explorer (IN PROGRESS)
    - drs dependencies     (REWRITE)

## Functionality to add

 - argument: number of cores
     - default = 1
     - if higher than 1 allows use of numpy to use multiple cores?
     - if more than one input and not combined allowed parallisation?
	