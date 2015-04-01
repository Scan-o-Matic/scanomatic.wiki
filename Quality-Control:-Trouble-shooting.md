# All curves on all plates show parallell oddities (something happens more or less at the same time over all colonies on all plates)

## Data is missing

Probably no acceptable grayscale was detected.
Verify this by checking the `analysis.xml` or `analysis_slimmed.xml` for the `<OK>` tag.

### Test

Run `grep -o -e"<ok>.</ok>" analysis.xml`

If it shows zeros, then this is your problem.

### Solution

1. Recalibrate the fixture and rerun analysis
2. Inspect image if there may be reasons why the grayscale wasn't correctly detectd.
 * Scratches etc -> Replace grayscale on fixture and rerun experiment
 * Bent/Not straight -> Fix placement on fixture and rerun experiment.

## There's data but it is very noisy / jumps up and down / looks like two parallell curves / nothing looks like curves.

Typically, this will be caused by the grayscale too.

### Test

In ipython:

    import scanomatic.io.project_log as pl
    from matplotlib import pyplot as plt
    import numpy as np
    D = [i['grayscale_values'] for i in pl.get_image_entries("/path/to/your.1_pass.analysis")]
    plt.imshow(np.asarray(D).T)
    plt.show()

The displaying image should be red at top and blue at bottom and homogenously so along the x-axis.

### Solution 

If the image looks nothing like it should:

1. Verify that you are using the correct fixture / recalibrate the fixture -> rerun analysis.
2. If that doesn't help, verity that there's nothing physically wrong with the grayscale. If there is, get a new gray scale or fix the problem and then rerun the experiment.
3. Contact us with your issue.

If the are vertical bands in the image that look different than the majority, the grayscale detection was not entirely stable.

1. Verify that your physical grayscale matches the setting in the fixture calibration
2. Verify that the grayscale is not damaged.
3. If there are only a few bad bands, these can be excluded from the analysis by deleting or renaming the image data for corresponding to that image. E.g. if there's a band at position 32 along the X axis, then remove or rename: `image_32_data.npy`

