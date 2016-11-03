This page illustrates how to do a manual re-gridding in the rare case that the grid was misplaced.

**This can now be performed from the analysis interface**

_Make sure you have not updated the fixture in the compilation step between the compilation files and the folder containing the analysis with the misplaced grids! In that case you need to rerun analysis first, before you can safely re-grid_

Manual re-gridding is triggered by passing gridding offsets (`model.grid_model.gridding_offsets`), while grid detection is invoked if this field is empty (`model.grid_model.gridding_offsets = None`, which is default). We'll get to this further down. 

**Implementation of this feature is currently only available in the `dev` and `experimental` branches of scanomatic and is not yet fully tested**

Before you start you need to ensure that the `scan-o-matic_server` is running. It is started automatically when `scan-o-matic` is launched, but you could also start it from a command-line by typing `scan-o-matic_server`.

Then, in a new terminal, navigate to the project of your interest and start `ipython`.

First we'll import the dependencies:

    from scanomatic.models.factories import analysis_factories
    from scanomatic.io.rpc_client import get_client
    import os

Second we need to create an instruction set for the analysis we wish to produce:

    model = analysis_factories.AnalysisModelFactory.create(
        output_directory="regridding",
        compilation=os.path.abspath("beta3_09_10_021115.project.compilation"),
        compile_instructions=os.path.abspath("beta3_09_10_021115.project.compilation.instructions"))

Some notes on this:

* We instruct to place the output in a new analysis folder called `regridding`. It is good practice to not use the same folder as the original analysis in case you mistake the offset you need and it also makes it clear that this is output is the result of a manual re-gridding.
* We currently have not told it to do any manual re-gridding (we'll get to it).
* In this example the project was named `beta3_09_10_021115`, you need to replace it by your own relevant file names.
* Because we use `os.path.abspath` and we started `ipython` in the relevant project directory our instructions will become the relevant absolute paths to the files.

Third, witch grids to use by pointing to the relevant directory (_not absolute paths_):

    model.grid_model.reference_grid_folder = 'analysis'

Some notes on this:

* If we don't specify this it will use the current analysis output directory's gridding.
* If the directory doesn't exist it will detect grids instead of using it manually, however it will keep the bias about how grids should be shifted (we'll get to that).
* Because grid detection is not fully deterministic even when repeated on the same image twice in a row, using offsets to bias grids when detecting can result in need of repeating the exercise until it happens to become right.

Forth we specify the offsetting we want: 

    model.grid_model.gridding_offsets = ((1, 0), (0, -2), None, (0, 0))

This code above implies that:

* we wish to update the grids of the first two plates
* while we want to do a novel grid detection on the third
* and keep the grid as it was on the forth plate.
* The first plate will be shifted one step along the **long axis** and be shifted **away** the reference grid origin position. _In a grid image this moves the grid to the **left**_
* The second plate will be shifted two steps along the **short axis** and **towards** the reference grid origin. _In a grid image this moves the grid **up**_

Finally the analysis is enqueued by:

    rc = get_client(admin=True)
    rc.create_analysis_job(analysis_factories.AnalysisModelFactory.to_dict(model))

The progress can be monitored in the Scan-o-Matic interface as usual.
There are many more settings possible on the `model` object, but those are not explained here.