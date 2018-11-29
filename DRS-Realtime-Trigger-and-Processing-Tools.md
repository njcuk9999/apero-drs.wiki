# Realtime Trigger
In the current trigger, there is a listener process which is triggered by endgo. Currently the listener is responsible for firing off all parts of the reduction for each file it is passed. The new model is that the listener will only run pre-processing on the file. The pre-processing updates the index.fits file which can be leveraged to keep track of what files already exist, removing the need for extra book-keeping logic in the trigger.

In fact, the index

# Shared functionality
## Index reading
1. Read index.fits
2. Make sure ordered by date/time
3. Split up into sequences
4. Split by DPRTYPE (for calibrations at least, what about for objects?)
Do we want to do the pre calibrations separate from the post? Or double up on each step for re-processing?

## Calibrations

Will need to run twice per night (calibrations at start and end of night).

#TODO
Add table with DPRTYPE rules based on Claire's excel sheet