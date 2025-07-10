Below are details about the datasets to store in seis-lab-data catalog. These were initially provided by the client and then further analyzed.

## Dataset schema considerations

The information provided by the client is implicitly defining some of the required properties that a both a survey and a survey-related record
instances should have.

### Domain types

According to the client each dataset belongs to a certain domain:

- D1. Geophysical
- D2. Geotechnical


### Dataset types

According to the client each dataset has a certain type:

- T1. Bathymetry
- T2. Backscatter
- T3. Seismic
- T4. Magnetometer/gradiometer
- T5. Superficial sediment samples
- T6. Cores
- T7. CPT tests


### Workflow stages

The client classifies each dataset according to the following stage:

- S1. Raw data
- S2. Quality control data
- S3. Processed data
- S4. Interpreted data


# MBES/BATHY

- **Acronym:** MBES/BATHY (aka mbes-bathy)
- **Method type:** D1. Geophysical
- **Data type:** T1. Bathymetry
- **Purpose of this data:** Multibeam echo sounder - bathymetry data

## Related file formats

### `HIPS Project`

This format is used as:

- Processed data - primary file formats

##### Notes

This seems to refer to a directory containing project files related to the [CARIS HIPS and SIPS] software, which is a product for processing hydrographic survey data.

[CARIS HIPS and SIPS]: https://www.teledynecaris.com/en/products/hips-and-sips/



### `ascii (xyz.txt)`

This format is used as:

- Raw data - primary file formats
- Quality control data - primary file formats
- Processed data - other file formats
- Interpreted data 
  - primary file formats
  - other file formats


##### Notes

This is a text-based format.


### `.asc`

This format is used as:

- Interpreted data - primary file formats

##### Notes



### `.csar`

This format is used as:

- Interpreted data - primary file formats


##### Notes

This seems to be a CARIS Spatial Archive file, a raster format for gridded bathymetry and elevation, as per https://docs.safe.com/fme/2017.1/html/FME_Desktop_Documentation/FME_ReadersWriters/csar/csar.htm



### `.flt`

This format is used as:

- Processed data - other file formats
- Interpreted data 
  - primary file formats
  - other file formats

##### Notes


### `.gdb`

This format is used as:

- Raw data - other file formats
- Quality control data - other file formats
- Processed data - other file formats
- Interpreted data 
  - primary file formats
  - other file formats

##### Notes


### `.GeoTiff`

This format is used as:

- Processed data
  - primary file formats
  - other file formats
- Interpreted data - primary file formats

##### Notes


### `kmall`

This format is used as:

- Raw data - primary file formats

##### Notes

This seems to be data from a Kongsberg product. The format is binary and is documented at https://www.kongsbergdiscovery.online/sis/kmall/html/index.html


### `.shp`

This format is used as:

- Raw data - Other file formats
- Quality control data - Other file formats
- Processed data - other file formats
- Interpreted data - other file formats

##### Notes


### `.xls`

This format is used as:

- Raw data - Other file formats
- Quality control data - Other file formats
- Processed data - other file formats


##### Notes



