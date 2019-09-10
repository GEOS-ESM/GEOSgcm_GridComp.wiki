# Running regular replay
## In your AGCM.rc file find and uncomment these lines:

```
#   REPLAY_MODE: Regular
#   REPLAY_FILE: /discover/nobackup/projects/gmao/share/gmao_ops/verification/MERRA2_MEANS/ana/Y%y4/M%m2/MERRA-2.ana.eta.%y4%m2%d2_%h2z.nc4
```

This will "replay" to the Merra-2 analysis

#Running zero-increment replay

## In addition the lines uncommented to perform replay you need to need to set these lines in the AGCM.rc:
```
   REPLAY_P:  NO   
   REPLAY_U:  NO    
   REPLAY_V:  NO   
   REPLAY_T:  NO   
   REPLAY_QV: NO    
   REPLAY_O3: NO    
   REPLAY_TS: NO    
```

This will perform the replay but the increments constructed in the replay procedure will be zero. In principle the results of the run should be identical to the result you obtained from running without replay.
