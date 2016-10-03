This is the best practice default way of performing a Scan-o-matic experiment.

_The document is currently being written and may undergo major revisions_

# (0) Preparing Scan-o-matic for the first time

First thing you should do before starting your first experiment in a scanner is to [[setup a fixture|Fixtures]].
Once it is setup, it can be used over and over indefinitely so name the fixture wisely, e.g. _Scanner 1_, and write that name on the fixture too to avoid mix-ups in the future.

# (1) Experimental design


# (2) Preparation of media

## Sterile filter


## Casting of plates

If you have a plate pourer robot it is highly recommended that you use it.

### Plate pouring robot

### Manual pouring

__WORK STERILE BY FLAME (you may also need it for step 5 below)__

1. Mix
2. Cool to __ C
3. Measure 50mL in Falcon tube
4. Pour contents slowly from tube.
5. If bubbles appear and media isn't heat sensitive, use Bunsen burner flame on area (a quick flaming) to remove bubble. _If stressor or content in media is heat sensitive, discard plates that have more than a very few bubble directly at the edge of the plate._

# (3) Pinning

* __Ensure that the plates don't have a wet surface__
* Each source colony should only be pinned from a maximum of __ times.
* If you are pinning to start an experiment, don't pin more than 4 plates at a time, else you will have substantial difference in time between pinning and first image between the plates.

## Wet to Solid pinning

## Solid to solid pinning

# (4) Starting experiment

## Preparing the scanner.

* __NEVER USE EtOH ON THE FIXTURE & AVOID CLEANING IT AS FAR AS POSSIBLE. IF YOU MUST CLEAN IT USE LENS TISSUE, NOT REGULAR PAPER AND STAY AWAY FROM THE CALIBRATION STRIP__*
* If you need to clean the scanner, __first carefully remove the fixture and place it somewhere safe where it won't collect dust nor be exposed to scratching__. Use lens tissues, __not ordinary paper__ and EtOH. Let the scanner stay open until the surface is fully dried. _If you trap liquid between your plates and the scanner you will ruin you experiment, so it is worth waiting a couple of extra seconds_.
* Ensure that all plates are properly placed inside their slots and that the fixture is properly placed in the scanner.
* __Remove the lids from the plates__
* __Carefully__ lower the scanner lid, to ensure that you don't move the plates while doing so, to ensure that you don't scratch the glass of the scanner lid, and __to ensure that the lid rests perfectly even on all plates__.

## The user interface

* In your web browser go to `localhost:5000` and click on experiment. 
* Fill in __all__ the information with sufficient detail. You will hate yourself for being sloppy.

For more information look at [[start the experiment|Experiment]].

* Press `start`. This will not only run the experiment for you (scanning at your set interval), but automatically run through all of the analysis too.

# (5) When the experiment is done

__REMOVE YOUR PLATES FROM THE SCANNER__ because we don't want to culture microbes outside our experiments in the scanner!

With the resulting phenotypes you then should do some [[quality control|QC]] followed by [[spatial bias normalisation|Normalisation]] and then from these interfaces you can export your results.