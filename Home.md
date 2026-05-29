Here are some notes to help understand 
- how the plugin works so you contribute to its improvement
- how to analyse PANOSETI/Dark100 data using ctapipe (click [here](#How to use this plugin?) to skip to this part)

# What is ctapipe?

[ctapipe](https://ctapipe.readthedocs.io/en/latest/) is the low-level data processing pipeline software for [CTAO](https://www.ctao.org). [Gammapy](https://gammapy.org) is the high-level data-analysis package.

Based on the description (here, in my own words) of commonly-used data levels, "low-level" refers to data levels $\leq$ DL3 and "high-level" to all levels above.

| Data level | Short description | Data content and format | Necessary processing to reach this level | Pipeline |
|:----:|:----------:|:--------------------:|:--------------------:|:----------:| 
| R0 | Raw data | Raw instrument output | Nothing | ? |
| R1/DL0 | Raw data with preliminary calibration | 3D array per event (waveform samples per pixel, per telescope) | Pedestal subtraction + preliminary calibration (ADC -> electron counts) + optional zero suppression | ctapipe |
| DL1(_IMAGES,_PARAMETERS) | Processed data | 2D array per event (pulse height per pixel, per telescope) | Image cleaning (noise/Cherenkov pixels) + parameterization (Hillas) | ctapipe |
| DL2 | Reconstructed data | Energy, direction, event type? per event | Stereo reconstruction + gamma/hadron separation | ctapipe
| DL3 | Reduced reconstructed data with IRFs | Effective area, PSF, energy dispersion per observation | Instrument response folding, data binned in energy/direction | ctapipe? |
| DL4 | Binned datasets | E vs. spatial bins: sky maps | Binning reconstructed events into sky maps/energy spectra | Gammapy
| DL5 | Science datasets | Flux values, spectral parameters, light curves | Flux computation, spectral fitting, temporal analysis | Gammapy |
| DL6 | Derived science data | Catalog tables, source lists, fitted parameters | Everything | Gammapy? |
 

# Why ctapipe for PANOSETI?

[ctapipe](https://ctapipe.readthedocs.io/en/latest/) is open-source and has a large team of active contributors with a lot of experience in gamma-ray data analysis. For many of the processing steps like image cleaning or reconstruction, several algorithms have already been implemented and tested inside the [ctapipe](https://ctapipe.readthedocs.io/en/latest/) framework. If new algorithms are needed, anyone is welcome to contribute. 

The essential difference between PANOSETI data and CTAO data is this: CTAO data are waveforms. For each event, for each pixel, the raw data is a list of points that were sampled along the waveform (time-dependent info). Whereas PANOSETI data has a pulse height value, therefore one value per pixel per event. Although the time-dependent data can be used to do some time-based cleaning, it is discarded when going from R0 to DL1. This means that raw PANOSETI data can be seen as R0 data that has the format of DL1. Or it can be artificially rendered into a 3D format by adding synthetic data to form a waveform that would correspond to the pulse height. This would also allow us to use [ctapipe](https://ctapipe.readthedocs.io/en/latest/) from lower steps. Although, PANOSETI uses a custom [pypff](https://github.com/panoseti/pypff) format, no matter how we consider the data level, many of the processing steps are the same. Therefore, instead of writing each algorithm by hand to apply them on this data, a plugin allows PANOSETI data to be processed using [ctapipe](https://ctapipe.readthedocs.io/en/latest/).

# What does this plugin do?

The plugin is structured in the following way:
```text
panoseti_ctapipe_plugin/
├── __init__.py
├── pyproject.toml
├── setup.py
├── utils/
│   ├── __init__.py
│   ├── calibration.py
│   ├── coincidence.py
│   ├── data_filtering.py
│   ├── meridian_flip.py
│   ├── pedestal_pedvar.py
│   ├── pointing_offset.py
│   ├── timing.py
│   └── visualisation.py
└── plugin_src/
    ├── __init__.py
    ├── eventsource.py
    ├── functions.py
    └── instrument.py

```


# How to use this plugin?

Clone this repository and while in the base directory, do:

```
pip install -e .
```
if you would like to be able to edit the plugin.