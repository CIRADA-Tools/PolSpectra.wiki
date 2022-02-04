# PolSpectra

PolSpectra is a Python3 package for radio astronomy. Its purpose is to facilitate the creation, access, and manipulation of full Stokes spectra of radio sources in the PolSpectra format, as defined by Van Eck et al. 2022 (in prep).

The package defines the polarizationspectra class, which serves as a wrapper around an Astropy Table and ensures that all the necessary columns are included.



## Installation

This package is available through PyPi and can be installed through pip in the usual way: `pip install Polspectra`.

Alternatively, it can be downloaded [(here)](https://github.com/CIRADA-Tools/PolSpectra/archive/refs/heads/master.zip) and either installed using setup.py (`python setup.py install`) or included in your Python path manually.

Dependencies: astropy, numpy

## Package Usage
After installation, the package can be imported in the usual way: `import polspectra`

The main functions are listed [here](https://github.com/CIRADA-Tools/PolSpectra/wiki/Functions).

Some discussion of the concepts underlying the PolSpectra format, and some example code, can be found [here](https://github.com/CIRADA-Tools/PolSpectra/wiki/Usage-and-concepts).