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

## File formats

#### `HIPS Project`

This format is used by:

| dataset | stage | primary output | secondary output |
| - | - | - | - |
| mbes-bathy | S3. Processed data | x | - |

##### Notes

This seems to refer to a directory containing project files related to the [CARIS HIPS and SIPS] software, which is a product for processing hydrographic survey data.

[CARIS HIPS and SIPS]: https://www.teledynecaris.com/en/products/hips-and-sips/


#### `.xyz`

This format is used as:

| dataset | stage | primary file | secondary file |
| - | - | - | - |
| mbes-bathy | S1. Raw data | x | - |
| mbes-bathy | S2. Quality control data | x | - |
| mbes-bathy | S3. Processed data | - | x |
| mbes-bathy | S4. Interpreted data | x | x |

##### Notes


#### `.asc`

This format is used as:

| dataset | stage | primary file | secondary file |
| - | - | - | - |
| mbes-bathy | S4. Interpreted data | x | - |

##### Notes


#### `.csar`

This format is used as:

| dataset | stage | primary file | secondary file |
| - | - | - | - |
| mbes-bathy | S4. Interpreted data | x | - |

##### Notes

This seems to be a CARIS Spatial Archive file, a raster format for gridded bathymetry and elevation, as per https://docs.safe.com/fme/2017.1/html/FME_Desktop_Documentation/FME_ReadersWriters/csar/csar.htm


#### `.flt`

This format is used as:

| dataset | stage | primary file | secondary file |
| - | - | - | - |
| mbes-bathy | S3. Processed data | - | x |
| mbes-bathy | S4. Interpreted data | x | x |

##### Notes


#### `.gdb`

This format is used as:

| dataset | stage | primary file | secondary file |
| - | - | - | - |
| mbes-bathy | S1. Raw data | - | x |
| mbes-bathy | S2. Quality control data | - | x |
| mbes-bathy | S3. Processed data | - | x |
| mbes-bathy | S4. Interpreted data | x | x |

##### Notes


#### `.GeoTiff`

This format is used as:

| dataset | stage | primary file | secondary file |
| - | - | - | - |
| mbes-bathy | S3. Processed data | x | x |
| mbes-bathy | S4. Interpreted data | x | - |

##### Notes


#### `kmall`

This format is used as:

| dataset | stage | primary file | secondary file |
| - | - | - | - |
| mbes-bathy | S1. Raw data | x | - |

##### Notes

This seems to be data from a Kongsberg product. The format is binary and is documented at https://www.kongsbergdiscovery.online/sis/kmall/html/index.html


#### `.shp`

This format is used as:

| dataset | stage | primary file | secondary file |
| - | - | - | - |
| mbes-bathy | S1. Raw data | - | x |
| mbes-bathy | S2. Quality control data | - | x |
| mbes-bathy | S3. Processed data | - | x |
| mbes-bathy | S4. Interpreted data | - | x |

##### Notes


#### `.xls`

This format is used as:

| dataset | stage | primary file | secondary file |
| - | - | - | - |
| mbes-bathy | S1. Raw data | - | x |
| mbes-bathy | S2. Quality control data | - | x |
| mbes-bathy | S3. Processed data | - | x |

##### Notes


# MBES/BATHY

- **Acronym:** MBES/BATHY (aka mbes-bathy)
- **Method type:** D1. Geophysical
- **Data type:** T1. Bathymetry
- **Purpose of this data:** Multibeam echo sounder - bathymetry data

## Related file formats

- [HPIS Project](#hips-project)
- [xyz](#xyz)
- [.asc](#asc)
- [.csar](#csar)
- [.flt](#flt)
- [.gdb](#gdb)
- [.GeoTiff](#geotiff)
- [kmall](#kmall)
- [.shp](#shp)
- [.xls](#xls)


# MBES/BSK

- **Acronym:** MBES/BSK (aka mbes-bsk)
- **Method type:** D1. Geophysical
- **Data type:** T2. Backscatter
- **Purpose of this data:** Multibeam echo sounder - backscatter data

## Related file formats

- [ascii (xyz)](#xyz)
- [.asc](#asc)
- [.csar](#csar)
- [.flt](#flt)
- [.gdb](#gdb)
- [.GeoTiff](#geotiff)
- [kmall](#kmall)
- [.shp](#shp)
- [.xls](#xls)

# SBP



# S-UHRS

# M-UHRS

# MAG

# SSS

# Sed

# Vib

# CPT

