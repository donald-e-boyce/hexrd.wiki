## Interface
<IMG src="tab-index.png" alt="tab for spot analysis" width=50%>

### GUI

* indexPanel.py<br>
Currently, there two subpanels, one for each indexing method.  The selection button
enables the appropriate panel and disables the other. 

### XRD
* indexer.py<br>
Two choices for indexing:  
  * GrainSpotter (indexer.GrainSpotter)<br>

>     rMats = gs(spotsForIndexing,
>                sgNum=194,
>                minFracG=1,
>                minCompl=minCompl,
>                nTrials=500000,
>                uncertainty=[tThTol * r2d, etaTol_fs.getVal('degrees'), omeTol_fs.getVal('degrees')],
>                nSigmas=2,
>                positionfit=True)

  * fiberSearch (indexer.fiberSearch)<br>

>       rMats = IDX.fiberSearch(spotsForIndexing, fsHKLs,
>                               iPhase=0,
>                               nsteps=360,
>                               minCompleteness=minCompl,
>                               minPctClaimed=0.50,
>                               friedelOnly=False,
>                               preserveClaims=False,
>                               dspTol=None,
>                               etaTol=etaTol_fs,
>                               omeTol=omeTol_fs,
>                               doRefinement=True,
>                               doMultiProc=True,
>                               debug=True,
>                               quitAfter=1,
>                               nCPUs=nCPUs)

## Discussion

## Examples
### Copper

## Issues
* 