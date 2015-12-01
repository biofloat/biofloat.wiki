# Cache file data load preference

During the development of the biofloat module this preference for what variables to load has emerged:

1. Default variables in ArgoData are DOXY_ADJUSTED, TEMP_ADJUSTED, PSAL_ADJUSTED
2. Those variables found in Delayed mode file names are loaded before other files
3. Then files named with the 'MR' code are examined
4. Then files named with the 'R' code
5. For each file the 0 profile is examined, then the 1 profile (for lower resolution bio variables)
6. Finally, the default variables can be overridden (without the '_ADJUSTED') in a separate load
