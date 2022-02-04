# Concepts
The PolSpectra standard is built around the idea of storing the full Stokes spectra of radio sources in a table format, using array columns to store the channelized data. Each row is a single radio source (or source component), and where possible a single observation so that observation-related metadata can be included.

The complicated part of this format, in terms of implementation, is accounting for the possibility of different rows in a table having different numbers of channels (different array lengths); this is necessary to allow tables from different observations/instruments to be combined. The other complicating factor is the desire to group observations of the same source, so that multiple rows can be uniquely identified as being associated together, while not losing metadata.

The first problem, variable array length, is solved in this Python implementation by turning the array columns into 'object' columns with an Astropy Table, where each element in the column is a Python object (specifically, a list or array). There is no requirement that all the objects be the same size, so different size arrays can be accommodated in the same column. The FITS format has a feature to allow such columns as well, although it is not well supported by the astropy.io.fits module so it takes a little work to successfully read and write such tables in FITS format (this module was written to handle that task for the user).  

The second problem, grouping rows belonging to the same source, is done using the source_number column. The values in this column are, in general, a property of the table and not of the sources/data themselves. When creating a PolSpectra table, it is up to the user to specify the grouping of rows into sources (if each row is a unique source, then this can simply be a list of unique integers). Care must be taken when combining different tables together, to ensure that different sources in the tables do not have overlapping source numbers. The `merge_tables()` method explicitly has a keyword for users to specify how to treat source numbers in the tables. There are also two convenience methods, `renumber_sources()` and `crossmatch_sources` that modify the source_number column if different ways.

When creating tables (the `from_arrays()` function, `add_column()` and `add_channel_column()` methods), three kinds of columns are assumed as possible inputs: 'scalar' columns (where each row has an identical single value, e.g., observation date or telescope) are expanded to have their single value applied to each row in the table; 'normal' or '1D' columns (which have one value per row) which act as normal table columns; and 'channel' or '2D' columns where have an array of values for each row. Channel columns are assumed to contain channel-wise values (one value per channel), with the same number of channels for all such columns (within a single row; different rows can have different numbers of channels).

# Examples
The following code demonstrates how to create a PolSpectra table (using random data).

First, generating random sources:
```
import numpy as np
import polspectra


def Faraday_thin_complex_polarization(freq_array,RM,Polint,initial_angle):
    """Function to produce Stokes Q/U spectra for Faraday simple source.
       freq_array = channel frequencies in Hz
       RM = source RM in rad m^-2
       Polint = polarized intensity in whatever units
       initial angle = pre-rotation polarization angle (in degrees)"""
    l2_array=(299792458./freq_array)**2
    Q=Polint*np.cos(2*(np.outer(l2_array,RM)+np.deg2rad(initial_angle)))
    U=Polint*np.sin(2*(np.outer(l2_array,RM)+np.deg2rad(initial_angle)))
    return np.squeeze(np.transpose(Q+1j*U))
    
#Set up channel frequencies for all sources.
N_chan=288
freq_arr=np.linspace(800e6,1088e6,num=N_chan)

N_spectra=100
#Creating random spectra. This produces lists of arrays for each Stokes parameter.
I_spectra=[]
Q_spectra=[]
U_spectra=[]
noise_amplitude=0.001
for i in range(N_spectra):
    #Stokes I spectra are power laws with random brightnesses.
    Ivalues=np.random.lognormal(mean=-2,
    				sigma=1,size=N_chan)*(freq_arr/np.mean(freq_arr))**-0.7
    polarization=Faraday_thin_complex_polarization(freq_arr,
    				RM=np.random.uniform(-1000,1000), #Random RM
                                  Polint=np.random.uniform(0,0.7), 
                                  	#Random fractional polarization
                                  initial_angle=np.random.uniform(0,180)) #Random angle
    I_spectra.append(Ivalues+noise_amplitude*np.random.normal(0,1,N_chan))
    Q_spectra.append(Ivalues*polarization.real+
    				noise_amplitude*np.random.normal(0,1,N_chan))
    U_spectra.append(Ivalues*polarization.imag+
    				noise_amplitude*np.random.normal(0,1,N_chan))

#Make the corresponding Stokes uncertainty arrays, for each source.
I_errors=[np.repeat(noise_amplitude,N_chan) for x in range(N_spectra)]
Q_errors=[np.repeat(noise_amplitude,N_chan) for x in range(N_spectra)]
U_errors=[np.repeat(noise_amplitude,N_chan) for x in range(N_spectra)]

#Random coordinates:
ra_array=np.random.uniform(0,360,N_spectra)
dec_array=np.random.uniform(-90,90,N_spectra)
```
It is important to note here that the Stokes spectra, and errors, are lists of arrays, as they will be used to make '2D' columns.

Now, creating the table and manipulating it:
```
#Create the PolSpectra table.
#Note that freq_arr is a single 1D array; the code knows it should be 2D or 
# a list of arrays, so it assumes all sources have the same frequency values 
# and expands it to the appropriate dimensions.
#Setting the source_number column using range(N_spectra) gives each source 
# a unique ID number.
#Quantities that are common to all sources, such as the beam size, 
#can be set for all sources using single values.
#Optional channels defined in the standard (such as channel_width) can also be added.
spectrumtable=polspectra.from_arrays(ra_array,dec_array,freq_arr,
                                    I_spectra,I_errors,Q_spectra,Q_errors,
                                    U_spectra,U_errors,
                                    source_number_array=range(N_spectra),
                                    unit='Jy',beam_major=0.01,
                                    beam_minor=0.01,beam_pa=0,
                                    coordinate_system='icrs',channel_width=1e6)
                                    
                                    
#Including an extra column, that isn't part of the standard:
extra_column=np.random.randint(0,100,size=N_spectra)
spectrumtable.add_column(extra_column,name='random_integer',
                         description='A random integer for each source',units='')
                         
#Manipulate table, extracting columns and rows, and a list of column names:
print(spectrumtable[10])
print(spectrumtable['ra'])
print(spectrumtable.columns)

#Extract all data for a specific source:
print(spectrumtable[spectrumtable['source_number'] == 5])


spectrumtable.write_FITS('example_polspectra.fits',overwrite=True)
table_from_file=polspectra.from_FITS('example_polspectra.fits')
```