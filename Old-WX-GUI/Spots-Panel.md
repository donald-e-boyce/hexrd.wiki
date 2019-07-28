# Spots Panel

<IMG src="tab-spots.png" alt="tab for spot analysis" width=50%>

## Interface
This is under development on **exp-spots** branch (boyce local fork, can push on request).

### GUI
* SpotsPanel.py <br>
defines _spotsPanel_ class;

### XRD
* Experiment.py<br>
  * defines [_SpotOptions_](SpotOptions) class and instantiates self._spotOpts (see spotOpts property);
  * has _findSpots_ method 
* spotFinder.py<br>
  see Spots.findSpotsOmegaStack()

## Discussion

## Examples
### Copper

## Issues
* Run spots using a reader list; have muli-selection capability