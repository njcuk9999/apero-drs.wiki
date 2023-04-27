# Quality control checks 

## Brainstorm

- apero_astrometrics (WP1)
    - check with apero_precheck and update for next semester (monthly)
        - [Assignee: Everyone]
        - [Contact: Neil]

- Check the number of files at each step
    - Currently use ARI
    - RAW vs PP vs Extracted vs Telluric
    - Code to check ESO archive (independent of Thomas code) to see if we have everything on disk
        -  Note: There is a rewrite of the ESO interface in astroquery that might be merged soon: https://github.com/astropy/astroquery/pull/2681. In the meantime I think the old version still works. For now I'm using my own PyVO-based wrapper https://github.com/vandalt/nirps-download, mostly copied from ESO examples.
       - [Assignee: Yuri]
       - [Contact: Thomas]



- Data checks
   - 1 check pixel shifts (corrected in pp) - may not be seen in  NIRPS (but seen in SPIRou)
       - [Assignee: Frédéric]
       - [Contact: Etienne]
   - 2 consistency of pointing vs coordinates  (pp)
       - [Assignee: Yuri]
       - [Contact: Etienne]
   - 1 check APERO qc varying with time
       - [Assignee: Frédéric]
       - [Contact: Neil]
   - 1 fraction of NaNs in e2ds (not tcorr)
       - [Assignee: Yuri]
       - [Contact: Etienne]
   - 1 fraction of NaNS in pp image
       - [Assignee: Yuri]
       - [Contact: Etienne]
   - 1 check if raw flats are saturated at peak (extension NINT)
       - [Assignee: Frédéric]
       - [Contact: Etienne]
   - 2 check if raw FP are saturated at peak (extension NINT)
       - [Assignee: Frédéric]
       - [Contact: Etienne]
   - 2 check if hot stars are saturated at peak (extension NINT)
       - [Assignee: Frédéric]
       - [Contact: Etienne]
   - 3 wave sol:
       - time series of cavity width 
       - [Assignee: ?]
       - [Contact: Etienne]
   - 3 check there is no outlier in shape A,B,C,D,dx,dy matrix
       - [Assignee: ?]
       - [Contact: Etienne]
   - 3 plot the sqrt(determinant(of ABCD matrix)) ... change in detector platescale
       - [Assignee: ?]
       - [Contact: Etienne]





