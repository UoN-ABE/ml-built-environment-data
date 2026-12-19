# Data for Machine Learning in the Built Environment

Teaching datasets for the workshops on data and machine learning in the built environment, Department of Architecture and Built Environment, University of Nottingham. The notebooks read these files directly from this repository, for example:

```python
DATA_URL = 'https://raw.githubusercontent.com/UoN-ABE/ml-built-environment-data/main'
df = pd.read_csv(f'{DATA_URL}/cleaned_Robin_education_Kiera.csv')
```

## Files

| File | What it holds | Source |
|---|---|---|
| `bdgp2_buildings_electricity.csv` | Hourly electricity (kWh), 2016 to 2017, for the 189 buildings on the Robin and Fox sites | BDG2 |
| `bdgp2_weather.csv` | Hourly weather for all BDG2 sites, 2016 to 2017 | BDG2 |
| `bdgp2_metadata.csv` | One row per BDG2 building: site, use, floor area, year built and more | BDG2 |
| `merged_Robin_education_Kiera.csv` | Robin_education_Kiera electricity joined to the Robin site weather | Derived from BDG2 |
| `cleaned_Robin_education_Kiera.csv` | The same building after the cleaning steps taught in the workshops | Derived from BDG2 |
| `bdgp2_meters_Hog_education_Sonia.csv` | Hog_education_Sonia (college laboratory): electricity, chilled water and steam, hourly, as published | BDG2 |
| `cleaned_Hog_education_Sonia.csv` | The same three meters with the Hog site air temperature; gaps of up to 6 hours filled by linear interpolation; real zero readings kept | Derived from BDG2 |
| `workshop3_checkpoint_sensor.csv` | A synthetic week of hourly temperature, humidity and CO2 readings with deliberately injected quality problems, for practising a data audit | Synthetic (fixed random seed) |
| `epc_homes.csv` | 46,143 energy performance certificates for homes in the NG (Nottingham) postcode area, one row per home: council area, property type, built form, age band, floor area, mains gas, main fuel, tenure, energy score and band (A to G). No address, postcode or certificate number | Derived from the Energy Performance of Buildings Register |

## Source and licence

The building and weather data come from the Building Data Genome Project 2 (BDG2), released under the Creative Commons Attribution 4.0 International licence (CC BY 4.0). Files marked "Derived from BDG2" are subsets or processed versions of that data and are shared under the same licence. If you use them, cite:

> Miller, C., Kathirgamanathan, A., Picchetti, B. et al. (2020). The Building Data Genome Project 2, energy meter data from the ASHRAE Great Energy Predictor III competition. *Scientific Data* 7, 368. https://doi.org/10.1038/s41597-020-00712-x

Original data: https://github.com/buds-lab/building-data-genome-project-2

The synthetic checkpoint file was made for teaching and may be reused freely under CC BY 4.0.

### Home energy ratings

`epc_homes.csv` is derived from the Energy Performance of Buildings Data for England and Wales, published by the UK government department responsible for housing (the Department for Levelling Up, Housing and Communities when this extract was downloaded) at https://epc.opendatacommunities.org/.

> Contains public sector information licensed under the Open Government Licence v3.0.

The register is published under two licences. The address and postcode fields are restricted (they contain Royal Mail and Ordnance Survey data) and may be used only for the purposes that licence names. Every other field is released under the Open Government Licence v3.0: https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/. This file holds only fields of the second kind, and can be reused under the same licence with the attribution above.

What was done to the register extract:

- **Removed:** address, postcode, postcode district, certificate number, dates and every other field not listed below.
- **Kept, with simpler labels:** `local_authority`, `property_type` (8 park homes counted as bungalows), `built_form` (enclosed terraces counted with their terrace type), `age_band` (ten bands, from "before 1900" to "2012 onwards"; certificates that give a single year are placed in their band), `floor_area` (m², whole numbers), `mains_gas` (Yes, No, Not recorded), `main_fuel` (Mains gas, Electricity, Oil, Other), `tenure` (Owner-occupied, Social rent, Private rent, Not recorded), `energy_score` (the calculated score on the certificate) and `band`.
- **Shuffled:** the rows are in random order (fixed seed), so the order carries no information.

Two cautions for anyone reusing it. The register's own licence notes that the data contains personal data: each row describes one home, and about a quarter of the rows are the only one with their combination of council area, type, form, age band and floor area, so a row can in principle be matched back to the public register. Use it for teaching and analysis of the housing stock, not to find out about particular homes. And the band is a standard calculation from how a home is built and heated, not a measurement of the energy a household uses.

