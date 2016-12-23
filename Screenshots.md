Note that some of the links below are broken while I figure out how to generate/upload the screenshots. The images are in need of updating anyways since they refer to old version of IPython and EIN. Hope no one finds the emacs light-soap theme too unappealing.

# Notebook
## Simple inline plot
![notebook_simple_plot.png](images/demo_plotnormal.PNG)

## Code completion
![notebook_auto_complete.png](images/notebook_auto_complete.PNG)

## Errors are highlighted
![notebook_errors.png](images/notebook_errors.PNG)

## Tooltip help (`C-c C-f`)
![notebook_tooltip.png](images/notebook_tooltip.PNG)

## Pager help (`C-u C-c C-f`)
![notebook_pager_help.png](images/notebook_pager_help.PNG)

# Notebook list
![notebooklist.png](images/notebooklist.PNG)

# Connected buffer

## Plotting in simple Python script

You can execute Python script in IPython by `C-c C-c` when the Python
script buffer is connected to notebook (notice `ein:c` in the modeline).
The result (if any) will be shown in the `*ein:shared-output*` buffer.

![connect_plot.png](images/connect_plot.PNG)

## Code completion in Python buffer

Code completion works in the connected buffer.

![connect_auto_complete.png](images/connect_auto_complete.PNG)

## Jump to the source (`M-.`)

You can jump to the source by `M-.`.
Notice that the Python buffer is automatically connected to the notebook
(`ein:c` in the modeline of the Python buffer).

![pytools_jump.png](images/pytools_jump.PNG)

## `M-x ein:pytools-hierarchy`

Commands start with `ein:pytools` are utility commands available in
the notebook buffer or connected buffer.
`ein:pytools-hierarchy` shows inheritance diagram when
[hierarchy magic](https://github.com/tkf/ipython-hierarchymagic) is
installed.

![pytools_hierarchy.png](images/pytools_hierarchy.PNG)

# EIN in zenburn theme

EIN with Emacs zenburn-theme and [customized matplotlib color scheme](https://github.com/tkf/matplotlibrc-zenburn) (just for fun).

![zenburn_plots.png](images/zenburn_plots.PNG)

# EIN Running an R Kernel

EIN will connect to a non-python kernel, though support for this feature is experimental at the moment.

![R-kernel-example.png](images/R-kernel-example.PNG)
